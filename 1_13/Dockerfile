FROM golang:1.16

WORKDIR /myapp
COPY . .
RUN go build

EXPOSE 8080
RUN go test ./...
ENV REQUEST_ORIGIN=localhost:5001

CMD ["./server"]
