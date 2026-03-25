# 13 — FastAPI: File Uploads & Storage

## Basic File Upload

```python
from fastapi import UploadFile, File, Form, HTTPException
import shutil
import os

@app.post("/upload")
async def upload_file(
    file: UploadFile = File(...),
    description: str = Form(None),    # Form field alongside file
):
    return {
        "filename": file.filename,
        "content_type": file.content_type,
        "size": file.size,
        "description": description,
    }


# Multiple files
@app.post("/upload/multiple")
async def upload_multiple(files: list[UploadFile] = File(...)):
    results = []
    for file in files:
        results.append({"filename": file.filename, "size": file.size})
    return results
```

---

## Validation + Save to Disk

```python
import uuid
from pathlib import Path

UPLOAD_DIR = Path("uploads")
UPLOAD_DIR.mkdir(exist_ok=True)

ALLOWED_IMAGE_TYPES = {"image/jpeg", "image/png", "image/webp", "image/gif"}
MAX_FILE_SIZE = 5 * 1024 * 1024   # 5 MB


async def validate_image(file: UploadFile) -> bytes:
    if file.content_type not in ALLOWED_IMAGE_TYPES:
        raise HTTPException(400, f"File type {file.content_type} not allowed")

    contents = await file.read()
    if len(contents) > MAX_FILE_SIZE:
        raise HTTPException(413, f"File too large. Max {MAX_FILE_SIZE // 1024 // 1024}MB")

    return contents


@app.post("/users/{user_id}/avatar")
async def upload_avatar(
    user_id: int,
    file: UploadFile = File(...),
    current_user: User = Depends(get_active_user),
):
    if current_user.id != user_id:
        raise HTTPException(403, "Cannot upload for another user")

    contents = await validate_image(file)

    # Generate safe filename
    ext = file.filename.rsplit(".", 1)[-1].lower() if "." in file.filename else "jpg"
    filename = f"{user_id}_{uuid.uuid4().hex}.{ext}"
    file_path = UPLOAD_DIR / filename

    with open(file_path, "wb") as f:
        f.write(contents)

    # Update user avatar in DB
    await user_repo.update(user_id, {"avatar_url": f"/uploads/{filename}"})

    return {"avatar_url": f"/uploads/{filename}"}


# Serve uploaded files
from fastapi.staticfiles import StaticFiles
app.mount("/uploads", StaticFiles(directory="uploads"), name="uploads")
```

---

## AWS S3 Upload (Production)

```bash
pip install boto3 aioboto3
```

```python
# app/services/storage.py
import aioboto3
from botocore.exceptions import ClientError
from app.config import settings


class S3Storage:
    def __init__(self):
        self.session = aioboto3.Session()
        self.bucket = settings.AWS_S3_BUCKET
        self.region = settings.AWS_REGION

    async def upload(
        self,
        file_bytes: bytes,
        key: str,
        content_type: str,
        public: bool = False,
    ) -> str:
        extra_args = {"ContentType": content_type}
        if public:
            extra_args["ACL"] = "public-read"

        async with self.session.client(
            "s3",
            region_name=self.region,
            aws_access_key_id=settings.AWS_ACCESS_KEY_ID,
            aws_secret_access_key=settings.AWS_SECRET_ACCESS_KEY,
        ) as s3:
            await s3.put_object(
                Bucket=self.bucket,
                Key=key,
                Body=file_bytes,
                **extra_args,
            )

        return f"https://{self.bucket}.s3.{self.region}.amazonaws.com/{key}"

    async def delete(self, key: str) -> None:
        async with self.session.client("s3", ...) as s3:
            await s3.delete_object(Bucket=self.bucket, Key=key)

    async def get_presigned_url(self, key: str, expires: int = 3600) -> str:
        """Generate temporary URL for private files."""
        async with self.session.client("s3", ...) as s3:
            url = await s3.generate_presigned_url(
                "get_object",
                Params={"Bucket": self.bucket, "Key": key},
                ExpiresIn=expires,
            )
        return url


storage = S3Storage()


@app.post("/users/{user_id}/avatar")
async def upload_avatar(
    user_id: int,
    file: UploadFile = File(...),
    current_user: User = Depends(get_active_user),
):
    contents = await validate_image(file)

    key = f"avatars/{user_id}/{uuid.uuid4().hex}.jpg"
    url = await storage.upload(contents, key, file.content_type, public=True)

    await user_repo.update(user_id, {"avatar_url": url})
    return {"avatar_url": url}
```

---

## Image Processing with Pillow

```bash
pip install Pillow
```

```python
from PIL import Image
import io

async def resize_and_compress(contents: bytes, max_size: int = 800) -> bytes:
    """Resize image and compress to JPEG."""
    img = Image.open(io.BytesIO(contents))

    # Convert RGBA to RGB (for JPEG)
    if img.mode in ("RGBA", "LA", "P"):
        background = Image.new("RGB", img.size, (255, 255, 255))
        if img.mode == "P":
            img = img.convert("RGBA")
        background.paste(img, mask=img.split()[-1] if img.mode == "RGBA" else None)
        img = background

    # Resize maintaining aspect ratio
    if max(img.width, img.height) > max_size:
        img.thumbnail((max_size, max_size), Image.LANCZOS)

    # Save as JPEG
    output = io.BytesIO()
    img.save(output, format="JPEG", quality=85, optimize=True)
    return output.getvalue()
```

---

## File Download Response

```python
from fastapi.responses import FileResponse, StreamingResponse

@app.get("/files/{filename}")
async def download_file(filename: str, current_user: User = Depends(get_active_user)):
    file_path = UPLOAD_DIR / filename
    if not file_path.exists():
        raise HTTPException(404, "File not found")

    return FileResponse(
        path=file_path,
        filename=filename,
        media_type="application/octet-stream",
    )


# Stream large file from S3
@app.get("/files/{key}/stream")
async def stream_file(key: str):
    async def stream_generator():
        async with storage.session.client("s3") as s3:
            response = await s3.get_object(Bucket=storage.bucket, Key=key)
            async for chunk in response["Body"]:
                yield chunk

    return StreamingResponse(
        stream_generator(),
        media_type="application/octet-stream",
        headers={"Content-Disposition": f"attachment; filename={key.split('/')[-1]}"},
    )
```

---

## Next Steps
→ `14_ADVANCED_PATTERNS.md` — Caching, events, advanced patterns
