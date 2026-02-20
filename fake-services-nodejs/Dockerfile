FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
# Install typescript and ts-node globally, plus project dependencies
RUN npm install -g typescript ts-node && npm install
COPY . .
# Run the worker script exactly as the README dictates
CMD ["ts-node", "src/app.ts"]