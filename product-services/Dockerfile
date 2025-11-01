FROM node:18

WORKDIR /app

# Copy file dependency definition dulu
COPY package*.json . /

# Install dependencies
RUN npm install

# Lalu copy semua file proyek
COPY . .

EXPOSE 3000
CMD ["npm", "start"]