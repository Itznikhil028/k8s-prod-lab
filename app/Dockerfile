# Stage 1: prepare static assets
FROM alpine:3.21 AS builder
WORKDIR /src
COPY index.html .

# Stage 2: minimal runtime image
FROM nginx:1.27-alpine
COPY --from=builder /src/index.html /usr/share/nginx/html/index.html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
