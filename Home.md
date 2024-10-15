Welcome to the addone-webdav wiki!

To build:
`shell
docker volume create codes
docker run -it -v codes:/codes -v "C:\\":/host bitnami/node:16 bash
npm install -g pnpm@8
pnpm install
pnpm build:prod.addone
`