FROM denoland/deno:alpine-2.8.3
ENV DENO_CERT=./NSrootcaCert.pem
WORKDIR /app
COPY . .
RUN deno cache main.ts
CMD ["deno", "run", "--allow-read", "--allow-net", "--allow-env", "--env-file=dev.env", "main.ts"]
EXPOSE 80