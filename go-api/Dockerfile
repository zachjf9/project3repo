FROM golang:1.22-alpine AS build
WORKDIR /app

COPY go.mod main.go ./
RUN CGO_ENABLED=0 go build -o server main.go

FROM alpine:3.22
WORKDIR /app

COPY --from=build /app/server .

EXPOSE 9090

CMD ["./server"]
