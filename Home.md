Welcome to the docker-essentials wiki!

Docker Basic Commands:

1. docker pull [image-name]

2. docker run [image-name]

3. docker run -d [image-name]

4. docker ps

5. docker ps -a

6. docker images

7. docker exec [conatiner-name] [command]

8. docker exec -it [conatiner-name] [command]

9. docker attach [container-id]

10. docker rm [container-id]

11. docker rmi [image-id]


Docker run commands


Docker Images
EntryPoints vs Command

EntryPoint: uses for fixed commands, passing params while docker run will get appended to EntryPoint of Dockerfile, but if forcibly wants to change entry point while docker run can be done by using --entrypoint 

Assume Dockerfile has EntryPoint: "cmd param1" then below "cmd param2" will get appended to "cmd param1"

Example: 
Given command: docker run [image-name] ["cmd param2"] or docker run [image-name] cmd_param2
Actual command: docker run [image-name] ["cmd param1", "cmd param2"] or docker run [image-name] cmd_param1 cmd_param2

Forciby Replace Entrypoint Example:
Given command: docker run [image-name] --entrypoint cmd_param3 [image-name] cmd_param2
Actual command: docker run [image-name] [image-name] cmd_param3 cmd_param2

Command: uses for nonfixed commands or arguments, passing params while docker run will replace CMD of Dockerfile

Assume Dockerfile has CMD: ["cmd param1", "cmd param2"] then below ["cmd param3", "cmd param4"] will get replace ["cmd param1", "cmd param2"]
Example:
Given command: docker run [image-name] ["cmd param3", "cmd param4"] or docker run [image-name] cmd_param3 cmd_param4
Actual command: docker run [image-name] ["cmd param3", "cmd param4"] or docker run [image-name] cmd_param3 cmd_param4



