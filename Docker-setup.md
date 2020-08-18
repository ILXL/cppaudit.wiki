#Download base image ubuntu
FROM ubuntu

# Update Software repository
RUN apt-get update 

# Install apps necessary to run unit test
RUN apt-get install -y clang git clang-tidy clang-format make cmake nano libgtest-dev libgmock-dev