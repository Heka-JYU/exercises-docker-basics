FROM ubuntu

WORKDIR /myapp

RUN apt-get update && apt-get install -y curl
RUN curl -sL https://deb.nodesource.com/setup_16.x | bash
RUN apt install -y nodejs

COPY . .

RUN npm install
CMD ["serve", "-s", "-l", "5001", "build"]
