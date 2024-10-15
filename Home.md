Welcome to the addone-webdav wiki!

To build:
docker volume create codes
docker run -it -v codes:/codes -v "C:\\":/host bitnami/node:16 bash
