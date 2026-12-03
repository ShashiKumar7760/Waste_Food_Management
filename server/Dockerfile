
# 1. Use Node.js 20 with a lightweight Alpine Linux base
FROM node:20-alpine

# 2. Set the working directory inside the container
WORKDIR /app

# 3. Copy dependency files first
COPY package*.json ./

# 4. Install production dependencies
RUN npm ci --omit=dev

# 5. Copy backend source code
COPY . .

# 6. Document the port used by the backend
EXPOSE 5000

# 7. Start the backend application
CMD ["npm", "start"]
