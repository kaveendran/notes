# Logging Best Practices for SMRT Testing Framework  
  
## Table of Contents  
1. [Introduction](#introduction)  
2. [Log Levels and When to Use Them](#log-levels-and-when-to-use-them)  
3. [Success and Failure Path Logging](#success-and-failure-path-logging)  
4. [Structured Logging for Modern Observability](#structured-logging-for-modern-observability)  
5. [Context and Correlation](#context-and-correlation)  
6. [Performance Considerations](#performance-considerations)  
7. [Security and Sensitive Data](#security-and-sensitive-data)  
8. [Integration with Observability Platforms](#integration-with-observability-platforms)  
9. [Code Examples](#code-examples)  
10. [Migration Guide](#migration-guide)  
  
---  
  
## Introduction  
  
This document defines logging standards for the SMRT Testing Framework to ensure:  
- **Consistent log quality** across all modules  
- **Efficient debugging** during development and production  
- **Compatibility** with modern log collectors (ELK Stack, Datadog, Grafana, etc.)  
- **Observability** through structured logging and OpenTelemetry integration  
- **Performance** with minimal overhead  
  
Modern observability requires logs to be structured, contextual, and correlated with traces and metrics. This guide ensures our logging practices support the three pillars of observability: logs, metrics, and traces.  
  
---  
  
## Log Levels and When to Use Them  
  
### Standard Python Log Levels  
  
| Level | Numeric Value | Use Case | Example |  
|-------|--------------|----------|---------|  
| **DEBUG** | 10 | Detailed diagnostic information for development and troubleshooting | Variable values, loop iterations, internal state |  
| **INFO** | 20 | Confirmation that things are working as expected | Successful operations, workflow milestones, startup/shutdown |  
| **WARNING** | 30 | Indication of something unexpected or potential future problems | Deprecated features, fallback usage, recoverable errors |  
| **ERROR** | 40 | Serious problem that prevented a specific operation from completing | Exception handling, failed operations, data validation errors |  
| **CRITICAL** | 50 | System-level failure that may cause the application to stop | Database unreachable, critical service down, unrecoverable state |  
  
### When to Use Each Level  
  
#### DEBUG Level  
- **Development and troubleshooting only** - Should not clutter production logs  
- Variable values and function parameters  
- Entering/exiting functions (sparingly)  
- Intermediate calculation results  
- Loop iterations and conditional branches  
  
**Example scenarios:**  
```python  
logger.debug(f"Processing user_id={user_id}, request_params={params}")  
logger.debug(f"Query returned {len(results)} results")  
logger.debug(f"Cache lookup for key '{cache_key}': {'HIT' if found else 'MISS'}")  
```  
  
#### INFO Level  
- **Normal application flow** - The "story" of what's happening  
- Successful completion of significant operations  
- Business logic milestones  
- Configuration loading  
- Service startup/shutdown  
- User actions (login, logout, resource creation)  
  
**Example scenarios:**  
```python  
logger.info(f"User '{username}' logged in successfully from IP {ip_address}")  
logger.info(f"Test suite '{suite_name}' completed: {passed}/{total} tests passed")  
logger.info(f"Report generated: {report_path} ({file_size} bytes)")  
```  
  
#### WARNING Level  
- **Unexpected but recoverable situations**  
- Deprecated feature usage  
- Fallback to default values  
- Performance degradation  
- Resource nearing limits  
- Retryable failures  
  
**Example scenarios:**  
```python  
logger.warning(f"API rate limit approaching: {current_usage}/{limit} requests used")  
logger.warning(f"Configuration key '{key}' not found, using default value: {default}")  
logger.warning(f"JWT token expires in {minutes} minutes, consider refreshing")  
```  
  
#### ERROR Level  
- **Operation failures** that are handled but significant  
- Exceptions that are caught and handled  
- Data validation failures  
- External service failures (API calls, database queries)  
- Resource not found errors  
  
**Example scenarios:**  
```python  
logger.error(f"Failed to save test results to database: {error}", exc_info=True)  
logger.error(f"External API call failed after {retry_count} retries: {api_url}")  
logger.error(f"Invalid test configuration for suite '{suite_id}': {validation_error}")  
```  
  
#### CRITICAL Level  
- **System-level failures** requiring immediate attention  
- Database connection lost  
- Critical external services unavailable  
- Unrecoverable application state  
- Security breaches detected  
  
**Example scenarios:**  
```python  
logger.critical(f"Database connection pool exhausted, application cannot continue")  
logger.critical(f"Authentication service unreachable, all requests will fail")  
logger.critical(f"Critical configuration missing: {required_config}, shutting down")  
```  
  
---  
  
## Success and Failure Path Logging  
  
### Success Path Logging  
  
**Principle:** Log at INFO level to track normal application flow and business outcomes.  
  
#### Key Guidelines  
1. **Log entry and exit points** of significant operations  
2. **Include contextual information** (IDs, counts, durations)  
3. **Be concise** - one log per milestone, not per line of code  
4. **Include business metrics** where relevant  
  
#### Success Path Examples  
  
```python  
# ✅ GOOD: Informative success loggingdef execute_test_suite(suite_id: str) -> TestResult:  
    logger.info(f"Starting test suite execution: suite_id={suite_id}")  
    # Load test cases    test_cases = load_test_cases(suite_id)    logger.info(f"Loaded {len(test_cases)} test cases for suite '{suite_id}'")  
    # Execute tests    results = run_tests(test_cases)    passed = sum(1 for r in results if r.status == "passed")  
    logger.info(        f"Test suite '{suite_id}' completed successfully: "        f"{passed}/{len(test_cases)} passed, duration={results.duration}ms"    )    return results  
# ❌ BAD: Too verbosedef execute_test_suite(suite_id: str) -> TestResult:  
    logger.info(f"About to execute test suite")    logger.info(f"Suite ID is {suite_id}")    logger.info(f"Calling load_test_cases function")    test_cases = load_test_cases(suite_id)    logger.info(f"load_test_cases returned")    logger.info(f"Got test cases")    # ... too many logs!  
```  
  
### Failure Path Logging  
  
**Principle:** Log at ERROR level with full context and use `exc_info=True` for exceptions.  
  
#### Key Guidelines  
1. **Always log exceptions** in error handling blocks  
2. **Use `logger.exception()`** inside except blocks for automatic traceback  
3. **Include context** that helps diagnose the root cause  
4. **Preserve error details** without exposing sensitive data  
5. **Log before re-raising** exceptions if adding context  
  
#### Failure Path Examples  
  
```python  
# ✅ GOOD: Comprehensive error loggingdef fetch_user_data(user_id: str) -> UserData:  
    try:        logger.debug(f"Fetching user data for user_id={user_id}")        response = api_client.get(f"/users/{user_id}")        response.raise_for_status()        data = response.json()        logger.info(f"Successfully fetched user data for user_id={user_id}")        return UserData.from_dict(data)  
    except requests.HTTPError as e:        logger.error(            f"HTTP error fetching user data: user_id={user_id}, "            f"status_code={e.response.status_code}, url={e.request.url}",            exc_info=True        )        raise  
    except requests.RequestException as e:        logger.error(            f"Network error fetching user data: user_id={user_id}, "            f"error_type={type(e).__name__}",            exc_info=True        )        raise  
    except ValueError as e:        logger.error(            f"Invalid JSON response for user_id={user_id}: {str(e)}",            exc_info=True        )        raise  
# ✅ GOOD: Using logger.exception() for automatic tracebackdef process_evaluation(eval_id: str) -> None:  
    try:        evaluation = Evaluation.objects.get(id=eval_id)        result = calculate_scores(evaluation)        save_results(result)    except Evaluation.DoesNotExist:        # Expected error, log at WARNING        logger.warning(f"Evaluation not found: eval_id={eval_id}")        raise    except Exception as e:        # Unexpected error, log with full context        logger.exception(f"Failed to process evaluation: eval_id={eval_id}")        raise  
# ❌ BAD: Generic error logging without contextdef fetch_user_data(user_id: str) -> UserData:  
    try:        return api_client.get(f"/users/{user_id}").json()    except Exception as e:        logger.error("Error occurred")  # Too generic!        raise  
```  
  
### Retry and Recovery Logging  
  
```python  
# ✅ GOOD: Log retries at appropriate levelsdef call_with_retry(operation_name: str, func, max_retries: int = 3):  
    for attempt in range(1, max_retries + 1):        try:            result = func()            if attempt > 1:                logger.info(f"{operation_name} succeeded on attempt {attempt}/{max_retries}")            return result        except Exception as e:            if attempt < max_retries:                logger.warning(                    f"{operation_name} failed on attempt {attempt}/{max_retries}, retrying... "                    f"Error: {str(e)}"                )                time.sleep(2 ** attempt)  # Exponential backoff            else:                logger.error(                    f"{operation_name} failed after {max_retries} attempts",                    exc_info=True                )                raise  
```  
  
---  
  
## Structured Logging for Modern Observability  
  
### Why Structured Logging?  
  
**Traditional (unstructured) logging:**  
```python  
logger.info(f"User {user_id} executed test {test_id} in {duration}ms with status {status}")  
```  
  
**Structured logging:**  
```python  
logger.info(  
    "Test execution completed",    extra={        "user_id": user_id,        "test_id": test_id,        "duration_ms": duration,        "status": status,        "event_type": "test_execution"    })  
```  
  
### Benefits of Structured Logging  
1. **Machine-parseable** - No regex needed for log analysis  
2. **Queryable** - Easy filtering by specific fields  
3. **Consistent** - Same field names across all logs  
4. **Type-safe** - Numbers are numbers, not strings  
5. **Dashboard-friendly** - Direct metrics extraction  
  
### Implementing Structured Logging  
  
#### Option 1: Using `extra` Parameter (Standard Library)  
  
```python  
import logging  
  
logger = logging.getLogger(__name__)  
  
# Add structured data via 'extra' parameter  
logger.info(  
    "User authentication successful",    extra={        "user_id": user.id,        "username": user.username,        "ip_address": request.META.get("REMOTE_ADDR"),        "auth_method": "jwt",        "duration_ms": auth_duration,        "event_type": "user_login"    })  
```  
  
#### Option 2: Using python-json-logger (Recommended)  
  
```bash  
pip install python-json-logger```  
  
**Configuration in `settings.py`:**  
```python  
LOGGING = {  
    'version': 1,    'disable_existing_loggers': False,    'formatters': {        'json': {            '()': 'pythonjsonlogger.jsonlogger.JsonFormatter',            'format': '%(asctime)s %(name)s %(levelname)s %(message)s',        },        'standard': {            'format': '{levelname} {asctime} {module} {message}',            'style': '{',        },    },    'handlers': {        'console': {            'class': 'logging.StreamHandler',            'formatter': 'json',  # Use JSON for console        },        'file': {            'class': 'logging.FileHandler',            'filename': f'{BASE_DIR}/logs/django.json.log',            'formatter': 'json',        },    },    'root': {        'handlers': ['console', 'file'],        'level': 'INFO',    },}  
```  
  
**Usage:**  
```python  
logger.info(  
    "Test suite execution completed",    extra={        "suite_id": suite.id,        "suite_name": suite.name,        "test_count": len(test_cases),        "passed_count": passed,        "failed_count": failed,        "duration_ms": duration,        "user_id": user.id    })  
```  
  
**Output:**  
```json  
{  
  "asctime": "2026-01-19T10:30:45.123Z",  "name": "test_suite.views",  "levelname": "INFO",  "message": "Test suite execution completed",  "suite_id": "suite-12345",  "suite_name": "API Integration Tests",  "test_count": 42,  "passed_count": 40,  "failed_count": 2,  "duration_ms": 8521,  "user_id": "user-789"}  
```  
  
### Standard Fields for All Logs  
  
Include these fields consistently across all structured logs:  
  
| Field | Description | Example |  
|-------|-------------|---------|  
| `timestamp` | ISO 8601 timestamp | `2026-01-19T10:30:45.123Z` |  
| `level` | Log level | `INFO`, `ERROR`, etc. |  
| `logger` | Logger name | `test_suite.views` |  
| `message` | Human-readable message | `Test suite execution completed` |  
| `event_type` | Category of event | `test_execution`, `user_login`, `api_call` |  
| `trace_id` | Distributed trace ID | `a1b2c3d4e5f6` |  
| `span_id` | Span ID within trace | `1a2b3c4d` |  
| `user_id` | User identifier | `user-789` |  
| `request_id` | Unique request ID | `req-abc123` |  
| `environment` | Environment name | `production`, `staging`, `dev` |  
  
---  
  
## Context and Correlation  
  
### Correlation IDs  
  
**Principle:** Every request should have a unique ID that propagates through all operations.  
  
#### Django Middleware for Request IDs  
  
```python  
# middleware/request_id.py  
import uuid  
import logging  
from django.utils.deprecation import MiddlewareMixin  
  
class RequestIDMiddleware(MiddlewareMixin):  
    """Add unique request ID to each request and log context."""  
    def process_request(self, request):        request_id = request.META.get('HTTP_X_REQUEST_ID', str(uuid.uuid4()))        request.request_id = request_id  
        # Add to thread-local storage for access anywhere        RequestIDContext.set(request_id)  
        return None  
    def process_response(self, request, response):        if hasattr(request, 'request_id'):            response['X-Request-ID'] = request.request_id        RequestIDContext.clear()        return response  
class RequestIDContext:  
    """Thread-local storage for request ID."""    _context = threading.local()  
    @classmethod    def set(cls, request_id: str):        cls._context.request_id = request_id  
    @classmethod    def get(cls) -> str:        return getattr(cls._context, 'request_id', None)  
    @classmethod    def clear(cls):        if hasattr(cls._context, 'request_id'):            delattr(cls._context, 'request_id')  
```  
  
#### Custom Log Filter for Request ID  
  
```python  
# logging_utils.py  
import logging  
from .middleware.request_id import RequestIDContext  
  
class RequestIDFilter(logging.Filter):  
    """Add request_id to all log records."""  
    def filter(self, record):        record.request_id = RequestIDContext.get() or 'no-request-id'        return True  
```  
  
**Update settings.py:**  
```python  
LOGGING = {  
    'filters': {        'request_id': {            '()': 'core.logging_utils.RequestIDFilter',        },    },    'formatters': {        'json': {            '()': 'pythonjsonlogger.jsonlogger.JsonFormatter',            'format': '%(asctime)s %(name)s %(levelname)s %(request_id)s %(message)s',        },    },    'handlers': {        'console': {            'class': 'logging.StreamHandler',            'formatter': 'json',            'filters': ['request_id'],        },    },}  
```  
  
### Distributed Tracing with OpenTelemetry  
  
OpenTelemetry is the industry standard for distributed tracing and observability.  
  
#### Installation  
  
```bash  
pip install opentelemetry-api opentelemetry-sdk opentelemetry-instrumentation-django```  
  
#### Basic OpenTelemetry Setup  
  
```python  
# core/otel_config.py  
from opentelemetry import trace  
from opentelemetry.sdk.trace import TracerProvider  
from opentelemetry.sdk.trace.export import BatchSpanProcessor, ConsoleSpanExporter  
from opentelemetry.instrumentation.django import DjangoInstrumentor  
from opentelemetry.sdk.resources import Resource  
  
def setup_opentelemetry():  
    """Initialize OpenTelemetry tracing."""    resource = Resource.create({        "service.name": "smrt-testing-framework",        "service.version": "0.13.0",        "deployment.environment": os.getenv("ENVIRONMENT", "development"),    })  
    provider = TracerProvider(resource=resource)    processor = BatchSpanProcessor(ConsoleSpanExporter())    provider.add_span_processor(processor)    trace.set_tracer_provider(provider)  
    # Auto-instrument Django    DjangoInstrumentor().instrument()  
# Call in settings.py or wsgi.py  
setup_opentelemetry()  
```  
  
#### Using Traces in Code  
  
```python  
from opentelemetry import trace  
  
tracer = trace.get_tracer(__name__)  
logger = logging.getLogger(__name__)  
  
def process_evaluation(eval_id: str):  
    with tracer.start_as_current_span("process_evaluation") as span:        span.set_attribute("eval_id", eval_id)  
        # Get trace context        trace_id = span.get_span_context().trace_id        span_id = span.get_span_context().span_id  
        # Log with trace context        logger.info(            "Processing evaluation",            extra={                "eval_id": eval_id,                "trace_id": format(trace_id, '032x'),                "span_id": format(span_id, '016x'),            }        )  
        try:            result = calculate_scores(eval_id)            span.set_attribute("score", result.score)            logger.info("Evaluation processed successfully", extra={"eval_id": eval_id})            return result        except Exception as e:            span.record_exception(e)            span.set_status(trace.Status(trace.StatusCode.ERROR))            logger.exception("Evaluation processing failed", extra={"eval_id": eval_id})            raise  
```  
  
---  
  
## Performance Considerations  
  
### 1. Avoid String Formatting in Hot Paths  
  
```python  
# ❌ BAD: String formatting happens even if DEBUG is disabledlogger.debug(f"Processing item {expensive_function(item)}")  
  
# ✅ GOOD: Lazy evaluationlogger.debug("Processing item %s", expensive_function(item))  
  
# ✅ BETTER: Check log level firstif logger.isEnabledFor(logging.DEBUG):  
    logger.debug(f"Processing item {expensive_function(item)}")  
```  
  
### 2. Use Sampling for High-Volume Logs  
  
```python  
import random  
  
class SamplingFilter(logging.Filter):  
    """Only log a percentage of messages."""  
    def __init__(self, sample_rate: float = 0.1):        super().__init__()        self.sample_rate = sample_rate  
    def filter(self, record):        return random.random() < self.sample_rate  
# Apply to high-volume loggers  
high_volume_logger.addFilter(SamplingFilter(sample_rate=0.01))  # Log 1%  
```  
  
### 3. Use Buffered Handlers for Performance  
  
```python  
from logging.handlers import MemoryHandler  
  
LOGGING = {  
    'handlers': {        'memory_buffer': {            'class': 'logging.handlers.MemoryHandler',            'capacity': 1000,  # Buffer up to 1000 records            'flushLevel': logging.ERROR,  # Flush on ERROR            'target': 'file',  # Target handler        },        'file': {            'class': 'logging.FileHandler',            'filename': 'logs/django.log',        },    },}  
```  
  
### 4. Asynchronous Logging with QueueHandler  
  
```python  
from logging.handlers import QueueHandler, QueueListener  
import queue  
  
# Create queue and handlers  
log_queue = queue.Queue(-1)  # Unlimited size  
queue_handler = QueueHandler(log_queue)  
file_handler = logging.FileHandler('logs/django.log')  
  
# Create listener in separate thread  
queue_listener = QueueListener(log_queue, file_handler)  
queue_listener.start()  
  
# Use queue handler  
logger.addHandler(queue_handler)  
```  
  
---  
  
## Security and Sensitive Data  
  
### 1. Never Log Sensitive Information  
  
**Sensitive data includes:**  
- Passwords, API keys, tokens  
- Credit card numbers, SSNs  
- Personal identifiable information (PII) without consent  
- Session IDs, authentication cookies  
- Internal IPs, infrastructure details  
  
```python  
# ❌ DANGEROUS: Logging sensitive datalogger.info(f"User logged in: username={username}, password={password}")  
logger.debug(f"API request: {request.headers}")  # May contain Authorization header  
  
# ✅ SAFE: Redact sensitive datalogger.info(f"User logged in: username={username}")  
logger.debug(f"API request: {redact_headers(request.headers)}")  
```  
  
### 2. Implement Data Sanitization  
  
```python  
# logging_utils.py  
import re  
  
SENSITIVE_PATTERNS = [  
    (re.compile(r'password["\s:=]+[^"\s,}]+', re.IGNORECASE), 'password=***REDACTED***'),    (re.compile(r'api[_-]?key["\s:=]+[^"\s,}]+', re.IGNORECASE), 'api_key=***REDACTED***'),    (re.compile(r'bearer\s+[a-zA-Z0-9\-._~+/]+', re.IGNORECASE), 'bearer ***REDACTED***'),    (re.compile(r'\d{13,19}'), '***CARD***'),  # Credit card numbers]  
  
class SanitizingFilter(logging.Filter):  
    """Remove sensitive data from log messages."""  
    def filter(self, record):        if isinstance(record.msg, str):            for pattern, replacement in SENSITIVE_PATTERNS:                record.msg = pattern.sub(replacement, record.msg)        return True  
# Add to all handlers  
for handler in logging.root.handlers:  
    handler.addFilter(SanitizingFilter())  
```  
  
### 3. Use Log Levels Appropriately in Production  
  
```python  
# settings.py  
if not DEBUG:  
    # In production, set minimum level to INFO    LOGGING['root']['level'] = 'INFO'  
    # Disable verbose libraries    LOGGING['loggers']['urllib3'] = {'level': 'WARNING'}    LOGGING['loggers']['requests'] = {'level': 'WARNING'}  
```  
  
---  
  
## Integration with Observability Platforms  
  
### Modern Log Collectors and Platforms  
  
| Platform           | Type         | Best For                      | Python Integration         |     |
| ------------------ | ------------ | ----------------------------- | -------------------------- | --- |
| **Datadog**        | SaaS APM     | Full-stack observability      | `ddtrace` library          |     |
| **Grafana Loki**   | Open-source  | Log aggregation with Grafana  | Promtail agent             |     |
| **ELK Stack**      | Open-source  | Enterprise search & analytics | Filebeat + Logstash        |     |
| **Splunk**         | Enterprise   | Security & compliance         | HEC (HTTP Event Collector) |     |
| **New Relic**      | SaaS APM     | Application monitoring        | `newrelic` library         |     |
| **AWS CloudWatch** | Cloud-native | AWS infrastructure            | boto3 + watchtower         |     |
| **Azure Monitor**  | Cloud-native | Azure infrastructure          | opencensus-ext-azure       |     |
  
### Exporter Configuration for Common Platforms  
  
#### 1. Datadog  
  
```bash  
pip install ddtrace```  
  
```python  
# settings.py  
LOGGING = {  
    'handlers': {        'datadog': {            'class': 'logging.StreamHandler',            'formatter': 'json',        },    },}  
  
# Start with ddtrace  
# ddtrace-run python manage.py runserver  
```  
  
#### 2. Grafana Loki (via Promtail)  
  
**Output JSON logs to file:**  
```python  
LOGGING = {  
    'handlers': {        'loki_file': {            'class': 'logging.FileHandler',            'filename': '/var/log/smrt-framework/app.json',            'formatter': 'json',        },    },}  
```  
  
**Promtail configuration (`promtail-config.yml`):**  
```yaml  
server:  
  http_listen_port: 9080  
positions:  
  filename: /tmp/positions.yaml  
clients:  
  - url: http://loki:3100/loki/api/v1/push  
scrape_configs:  
  - job_name: smrt-framework    static_configs:      - targets:          - localhost        labels:          job: smrt-framework          __path__: /var/log/smrt-framework/*.json    pipeline_stages:      - json:          expressions:            level: levelname            logger: name            message: message      - labels:          level:          logger:  
```  
  
#### 3. ELK Stack (Elasticsearch, Logstash, Kibana)  
  
```bash  
pip install python-elasticsearch```  
  
```python  
# settings.py  
LOGGING = {  
    'handlers': {        'elasticsearch': {            'class': 'logging.StreamHandler',  # Or custom ES handler            'formatter': 'json',        },    },}  
```  
  
**Filebeat configuration (`filebeat.yml`):**  
```yaml  
filebeat.inputs:  
  - type: log    enabled: true    paths:      - /var/log/smrt-framework/*.json    json.keys_under_root: true    json.add_error_key: true  
output.elasticsearch:  
  hosts: ["localhost:9200"]  index: "smrt-framework-%{+yyyy.MM.dd}"  
setup.kibana:  
  host: "localhost:5601"  
```  
  
#### 4. OpenTelemetry Collector (Universal)  
  
**Configuration (`otel-collector-config.yaml`):**  
```yaml  
receivers:  
  filelog:    include: [/var/log/smrt-framework/*.json]    operators:      - type: json_parser        timestamp:          parse_from: attributes.asctime          layout: '%Y-%m-%d %H:%M:%S'  
processors:  
  batch:    timeout: 10s  
exporters:  
  logging:    loglevel: debug  otlp:    endpoint: otelcol:4317  
service:  
  pipelines:    logs:      receivers: [filelog]      processors: [batch]      exporters: [logging, otlp]  
```  
  
---  
  
## Code Examples  
  
### Complete Example: Test Suite Execution  
  
```python  
import logging  
from opentelemetry import trace  
from django.http import JsonResponse  
from django.views import View  
  
logger = logging.getLogger(__name__)  
tracer = trace.get_tracer(__name__)  
  
class TestSuiteExecutionView(View):  
    """Execute a test suite with comprehensive logging."""  
    def post(self, request, suite_id: str):        with tracer.start_as_current_span("execute_test_suite") as span:            span.set_attribute("suite_id", suite_id)  
            # Extract trace context            trace_id = format(span.get_span_context().trace_id, '032x')            span_id = format(span.get_span_context().span_id, '016x')  
            logger.info(                "Test suite execution started",                extra={                    "event_type": "test_suite_started",                    "suite_id": suite_id,                    "user_id": request.user.id,                    "trace_id": trace_id,                    "span_id": span_id,                }            )  
            try:                # Load test suite                suite = TestSuite.objects.get(id=suite_id)                span.set_attribute("suite_name", suite.name)  
                logger.debug(                    f"Loaded test suite configuration",                    extra={                        "suite_id": suite_id,                        "test_count": suite.test_cases.count(),                        "timeout": suite.timeout_seconds,                    }                )  
                # Execute tests                start_time = time.time()                results = self._execute_tests(suite)                duration_ms = int((time.time() - start_time) * 1000)  
                # Log success                logger.info(                    "Test suite execution completed successfully",                    extra={                        "event_type": "test_suite_completed",                        "suite_id": suite_id,                        "suite_name": suite.name,                        "test_count": len(results),                        "passed_count": sum(1 for r in results if r.passed),                        "failed_count": sum(1 for r in results if not r.passed),                        "duration_ms": duration_ms,                        "user_id": request.user.id,                        "trace_id": trace_id,                    }                )  
                span.set_attribute("test_count", len(results))                span.set_attribute("duration_ms", duration_ms)                span.set_status(trace.Status(trace.StatusCode.OK))  
                return JsonResponse({                    "status": "success",                    "results": [r.to_dict() for r in results],                    "trace_id": trace_id,                })  
            except TestSuite.DoesNotExist:                logger.warning(                    "Test suite not found",                    extra={                        "event_type": "test_suite_not_found",                        "suite_id": suite_id,                        "user_id": request.user.id,                    }                )                span.set_status(trace.Status(trace.StatusCode.ERROR))                return JsonResponse({"error": "Suite not found"}, status=404)  
            except Exception as e:                logger.exception(                    "Test suite execution failed with unexpected error",                    extra={                        "event_type": "test_suite_error",                        "suite_id": suite_id,                        "error_type": type(e).__name__,                        "user_id": request.user.id,                        "trace_id": trace_id,                    }                )                span.record_exception(e)                span.set_status(trace.Status(trace.StatusCode.ERROR))                return JsonResponse({"error": "Internal error"}, status=500)  
    def _execute_tests(self, suite: TestSuite) -> list:        """Execute individual test cases."""        results = []  
        for i, test_case in enumerate(suite.test_cases.all(), 1):            logger.debug(                f"Executing test case {i}/{suite.test_cases.count()}",                extra={                    "suite_id": suite.id,                    "test_case_id": test_case.id,                    "test_case_name": test_case.name,                }            )  
            try:                result = test_case.execute()                results.append(result)  
                if not result.passed:                    logger.warning(                        "Test case failed",                        extra={                            "event_type": "test_case_failed",                            "suite_id": suite.id,                            "test_case_id": test_case.id,                            "test_case_name": test_case.name,                            "failure_reason": result.failure_reason,                        }                    )  
            except Exception as e:                logger.error(                    "Test case execution threw exception",                    extra={                        "event_type": "test_case_exception",                        "suite_id": suite.id,                        "test_case_id": test_case.id,                        "error_type": type(e).__name__,                    },                    exc_info=True                )                results.append(TestResult.failed(test_case, str(e)))  
        return results  
```  
  
### Example: Temporal Activity Logging  
  
```python  
import logging  
from temporalio import activity  
  
logger = logging.getLogger(__name__)  
  
@activity.defn  
async def evaluate_response_quality(payload: dict) -> dict:  
    """Evaluate response quality with comprehensive logging."""    eval_id = payload.get("evaluation_id")  
    logger.info(        "Starting response quality evaluation",        extra={            "event_type": "evaluation_started",            "evaluation_id": eval_id,            "activity_id": activity.info().activity_id,            "workflow_id": activity.info().workflow_id,        }    )  
    try:        # Get evaluation data        evaluation = await get_evaluation(eval_id)  
        logger.debug(            "Retrieved evaluation data",            extra={                "evaluation_id": eval_id,                "metric_count": len(evaluation.metrics),                "has_reference": bool(evaluation.reference_answer),            }        )  
        # Calculate scores        scores = {}        for metric in evaluation.metrics:            logger.debug(f"Calculating metric: {metric.name}", extra={"metric": metric.name})            score = await calculate_metric(metric, evaluation)            scores[metric.name] = score  
        # Log success        logger.info(            "Response quality evaluation completed",            extra={                "event_type": "evaluation_completed",                "evaluation_id": eval_id,                "scores": scores,                "average_score": sum(scores.values()) / len(scores),            }        )  
        return {"status": "success", "scores": scores}  
    except Exception as e:        logger.exception(            "Response quality evaluation failed",            extra={                "event_type": "evaluation_failed",                "evaluation_id": eval_id,                "error_type": type(e).__name__,                "activity_id": activity.info().activity_id,            }        )        raise  
```  
  
---  
  
## Migration Guide  
  
### Step 1: Update Logging Configuration  
  
**Update `core/settings.py`:**  
  
1. Install dependencies:  
```bash  
pip install python-json-logger opentelemetry-api opentelemetry-sdk opentelemetry-instrumentation-django```  
  
2. Add JSON formatter and request ID filter:  
```python  
LOGGING = {  
    'version': 1,    'disable_existing_loggers': False,    'filters': {        'request_id': {            '()': 'core.logging_utils.RequestIDFilter',        },    },    'formatters': {        'json': {            '()': 'pythonjsonlogger.jsonlogger.JsonFormatter',            'format': '%(asctime)s %(name)s %(levelname)s %(request_id)s %(message)s %(pathname)s %(lineno)d',        },        'verbose': {            'format': '{levelname} {asctime} {module} {request_id} {message}',            'style': '{',        },    },    'handlers': {        'console': {            'class': 'logging.StreamHandler',            'formatter': 'json' if not DEBUG else 'verbose',            'filters': ['request_id'],        },        'file': {            'class': 'logging.FileHandler',            'filename': f'{BASE_DIR}/logs/django.json.log',            'formatter': 'json',            'filters': ['request_id'],        },    },    'root': {        'handlers': ['console', 'file'],        'level': 'DEBUG' if DEBUG else 'INFO',    },}  
```  
  
### Step 2: Add Request ID Middleware  
  
Create `core/middleware/request_id.py` (see [Context and Correlation](#context-and-correlation) section).  
  
Add to `settings.py`:  
```python  
MIDDLEWARE = [  
    'core.middleware.request_id.RequestIDMiddleware',  # Add early in the list    # ... other middleware]  
```  
  
### Step 3: Update Existing Loggers  
  
**Before:**  
```python  
logger.info(f"Processing user {user_id}")  
```  
  
**After:**  
```python  
logger.info(  
    "Processing user",    extra={"user_id": user_id, "event_type": "user_processing"})  
```  
  
### Step 4: Add OpenTelemetry (Optional but Recommended)  
  
Create `core/otel_config.py` (see [Distributed Tracing](#distributed-tracing-with-opentelemetry) section).  
  
Initialize in `wsgi.py` or `asgi.py`:  
```python  
from core.otel_config import setup_opentelemetry  
setup_opentelemetry()  
```  
  
### Step 5: Gradual Rollout  
  
1. **Week 1:** Update configuration and middleware  
2. **Week 2:** Update critical paths (authentication, test execution)  
3. **Week 3:** Update evaluation and metrics modules  
4. **Week 4:** Update remaining modules and add OpenTelemetry  
  
---  
  
## Summary Checklist  
  
### For Every Log Statement  
  
- [ ] Use appropriate log level (DEBUG/INFO/WARNING/ERROR/CRITICAL)  
- [ ] Include relevant context (IDs, counts, durations)  
- [ ] Use structured logging with `extra` parameter  
- [ ] Avoid logging sensitive information  
- [ ] Use `exc_info=True` or `logger.exception()` for errors  
- [ ] Include trace_id and span_id when available  
- [ ] Use lazy evaluation for expensive operations in DEBUG logs  
- [ ] Write human-readable messages  
  
### For Production Deployment  
  
- [ ] JSON formatter configured  
- [ ] Request ID middleware enabled  
- [ ] Sensitive data filters applied  
- [ ] Log rotation configured  
- [ ] Minimum log level set to INFO  
- [ ] Log collector configured (Promtail, Filebeat, etc.)  
- [ ] Dashboards created in observability platform  
- [ ] Alerts configured for ERROR and CRITICAL logs  
- [ ] OpenTelemetry integrated (recommended)  
  
---  
  
## References and Further Reading  
  
### Official Documentation  
- [Python Logging HOWTO](https://docs.python.org/3/howto/logging.html)  
- [OpenTelemetry Python Documentation](https://opentelemetry.io/docs/languages/python/)  
- [Django Logging Documentation](https://docs.djangoproject.com/en/stable/topics/logging/)  
  
### Best Practices Guides  
- [11 Key Observability Best Practices You Should Know in 2026](https://spacelift.io/blog/observability-best-practices)  
- [10 Best Practices for Logging in Python](https://betterstack.com/community/guides/logging/python/python-logging-best-practices/)  
- [Why Structured Logging is Fundamental to Observability](https://betterstack.com/community/guides/logging/structured-logging/)  
- [OpenTelemetry Logging Explained](https://www.dash0.com/knowledge/opentelemetry-logging-explained)  
- [Practical Structured Logging for Modern Applications](https://www.dash0.com/guides/structured-logging-for-modern-applications)  
  
### Tools and Libraries  
- [python-json-logger](https://github.com/madzak/python-json-logger) - JSON logging formatter  
- [OpenTelemetry Python](https://github.com/open-telemetry/opentelemetry-python) - Distributed tracing  
- [Grafana Loki](https://grafana.com/oss/loki/) - Open-source log aggregation  
- [Datadog](https://www.datadoghq.com/) - Full-stack observability platform  
  
---  
  
**Document Version:** 1.0  
**Last Updated:** 2026-01-19  
**Maintainer:** SMRT Testing Framework Team