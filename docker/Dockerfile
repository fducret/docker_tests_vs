# To build the docker image:
# docker build -t testcontainer_vs/ubuntu:0.1 .
#
# To create the docker container and open the terminal
# This will create a volume for us to persist our files. We can mount this volume in other containers later if we like.
#   The volume differs from mounting a directory from the host OS, in that docker will manage it and we won't access it from the host. 
#   That way we don't have to worry about line endings and such.
# docker run --name testcontainer_vs -p 5000:22 -i -t testcontainer_vs/ubuntu:0.1
# 
# When done, just 'exit'
# 
# To start the already created docker container and open the terminal
# docker start --attach --interactive testcontainer_vs
#
# When done, just 'exit'

# Use the official Ubuntu image as the base image
FROM ubuntu:24.04
SHELL ["/bin/bash", "-c"]

# Install necessary dependencies
RUN apt-get update && apt-get install -y \
    g++ \
    rsync \
    zip \
    openssh-server \
    make

# As the user, make the directory we will map the volume to, as the user, so it has proper permissions
RUN mkdir -p /var/run/sshd

RUN echo 'PasswordAuthentication yes' >> /etc/ssh/sshd_config && \
    ssh-keygen -A

# expose port 22 
EXPOSE 22


# # Copy the source code into the container
# COPY /Leet_Code_problems/1700_Number_of_Students_Unable_to_Eat_Lunch/*.cpp .
# COPY /Leet_Code_problems/1700_Number_of_Students_Unable_to_Eat_Lunch/*.h .
# COPY 

# # Create build system
# RUN cmake -B build

# # Compile the C++ code
# RUN make

# # Command to run the API when the container starts
# CMD ["./DSA_training"]
