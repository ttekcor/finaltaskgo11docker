
FROM golang:1.22-alpine AS builder

RUN apk add --no-cache git

WORKDIR /app

COPY go.mod go.sum ./
RUN go mod download

COPY . .

RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o /bin/app ./

FROM alpine:3.19

RUN adduser -D -H appuser
USER appuser

WORKDIR /home/appuser

COPY --from=builder /bin/app /usr/local/bin/app

COPY --chown=appuser:appuser tracker.db ./tracker.db

CMD ["/usr/local/bin/app"] 