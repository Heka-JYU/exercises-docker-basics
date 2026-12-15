FROM ubuntu

WORKDIR /usr/src/app

COPY . .

EXPOSE 5001

RUN apt-get update && apt-get install -y curl
RUN curl -sL https://deb.nodesource.com/setup_16.x | bash
RUN apt install -y nodejs
RUN node -v && npm -v
RUN npm install
RUN npm run build

RUN npm install -g serve
CMD ["serve", "-s", "-l", "5001", "build"]

