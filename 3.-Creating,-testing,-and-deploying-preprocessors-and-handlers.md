DRAFT: jeffbl created this initial draft, but it likely contains errors until vetted by those actually building handlers and preprocessors!

Thanks to Siddharth and Rohan for creating a draft set of instructions, which this incorporates.

Although other wiki pages cover what preprocessors and handlers are, and general rules concerning docker and server use, this page directly discusses the path from getting code working on your local machine, through testing, and into production. This is partially McGill-specific, but the general approach is likely valid for anyone creating new preprocessors or handlers.


# Creating your preprocessor or handler

- We primarily work with docker on Linux. Although there is a [WSL: Docker for windows](https://docs.docker.com/desktop/windows/wsl/) that can apparently run Linux containers, this is not (yet) tested for our purposes.

- If you are starting from scratch, probably best to start with a minimal template unless there is another that is closer to what you're building: [Preprocessor minimal example](https://github.com/Shared-Reality-Lab/auditory-haptic-graphics-server/tree/main/preprocessors/hello-preprocessor). [Handler minimal example](https://github.com/Shared-Reality-Lab/auditory-haptic-graphics-server/blob/main/handlers/hello-handler).

- Follow any setup instructions found at the homepage of each repo. For example, make sure the schema submodules are also cloned.

- Install docker on your local machine.

- Document your code’s dependencies in a requirements.txt file. This file will be used by the Docker-container to install the dependencies required to execute your code. You can refer to github repo minimal examples mentioned above.

- Write the Dockerfile based on the minimal examples above. Note: Make sure that the DockerFile does not have any extension. 

- Place the DockerFile, requirements.txt and your code(e.g., .py file) in the same folder. Lets name this folder test_preprocessor for now. Place the test_preprocessor directory in the /preprocessor preprocessor of the github repo. (Handlers are similar.)

- In the schemas folder, run `docker build -t schemas .` Note: Make sure you add the trailing “.” post schemas, else you will get an error

- Go to your preprocessor folder and go into the test_preprocessor folder. Run `docker build -t "some_name" .` Note: Make sure you add the trailing “.”at the end, else you will get an error.

- Once build is complete `docker run --rm -p 3001:5000 “some_name”`. This runs the docker container.

- Test if the docker container runs successfully by either using postman or curl, e.g., `curl -H "Content-Type: application/json" -d@request.json http://localhost:3001/preprocessor`

- For a handler, since they run in parallel without dependencies between each-other, you can inject preprocessor output captured via the extension directly, and then check the output. [[Juliette - is this similar to the curl item above? The idea is that someone should be able to test a handler in isolation, without the entire system running, by just passing the preprocessor json?]]


# Testing preprocessors and handlers on unicorn

Once it is working on your local machine, you can move to testing on unicorn. This is particularly beneficial since you likely don't have all of the images for other parts of the project with which you need to integrate, and likely not a large GPU for running all of the models:

- Commit your code into your branch, and check that branch out on unicorn [[WAS: Now transfer the entire github repo to unicorn(using scp)]]

- Create a minimal test docker-compose.yml (to conserve memory, you can enable only the preoprocessors and handlers you need!), based on [docker-compose link](https://github.com/Shared-Reality-Lab/auditory-haptic-graphics-server/blob/main/docker-compose.yml).

- Once the docker-compose is modified, run the command `docker-compose up -d` to bring up all the containers. [[Question - What is the easiest way for people to get the latest images on unicorn, for testing? Assume this will be part of CI/CD chain once we have one?]]

- `docker ps -a` will show you all running containers, including their container IDs. `glances` will monitor running containers, and is good to keep active to watch container status.

- To get the internal IP of the orchestrator container, which handles remote requests, `docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' container_id`

- With the IP address, you can directly send a request.json file to simulate a request coming from the extension. [[Where to get the request.json?]] `curl -H "Content-Type: application/json" -d@request.json http://IP_address:8080/render/preprocess`

- To end-to-end test, recompile the extension to run against unicorn rather than bach. (Once browser#41 is resolved, this will no longer be necessary!)

- Test that you can install the extension and get the expected results when running against unicorn. `docker logs container_name` can help you see what might be going wrong.

- Once you are confident it is running well on unicorn, generate your pull request.


# Migrating to production (bach)

- Once pull request is completed, contact Juliette to have the image moved onto bach.


# FAQ

ISSUE: What if I need >6GB of GPU memory, given unicorn has only one 6GB video card?

ANSWER:  If you can run a smaller version of the model, or move it to run on CPU (even though slow) 


