# 1. Start from an official lightweight Node.js image
FROM node:20-alpine

# 2. Set the working directory inside the container
WORKDIR /app

# 3. Copy package files first (for layer caching) and install production deps
COPY package*.json ./
RUN npm ci --omit=dev

# 4. Copy the rest of your backend code
COPY . .

# 5. Document the port Express listens on (server.js uses 3000)
EXPOSE 3000

# 6. Command to run when the container starts
CMD ["node", "server.js"]