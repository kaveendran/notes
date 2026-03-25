==An== ==[_environment variable_](https://en.wikipedia.org/wiki/Environment_variable)== ==is a variable whose value is set outside the program, typically through functionality built into the operating system or microservice. An environment variable is made up of a name/value pair, and any number may be created and available for reference at a point in time.==

Python environment variables are key-value pairs stored in our operating system that contain configuration data for our applications. They allow us to:

- Store sensitive information (API keys, passwords) outside our source code
- Configure application behavior without changing code
- Switch between different environments (development, production) easily


methods to access and update the environmental vars 

os.getenv()
os.environ["KEY"]
.env file from dotenv load_dotenv()\
source ~/.bashrc   to setup permennt for every shell sessions

