# Node 24 LTS, slim image for a smaller attack surface
FROM node:24-trixie-slim

# Set the working directory in the container
WORKDIR /app

# Copy package.json and package-lock.json
COPY package*.json ./

# Install production dependencies only, from the lockfile. The server never runs a package
# manager, so npm, corepack and yarn are removed from the image once the install is done.
RUN npm ci --omit=dev \
    && npm cache clean --force \
    && rm -rf /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/corepack \
              /usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/corepack \
              /usr/local/bin/yarn /usr/local/bin/yarnpkg /opt/yarn-v* /root/.npm

# Create the data directory
RUN mkdir -p /app/data

# Copy the application code to the container
COPY ./src .
COPY entrypoint.sh /app/entrypoint.sh
RUN chown -R node:node /app && chmod +x /app/entrypoint.sh

# Expose the port your app runs on
EXPOSE 3000

# The entrypoint fixes ownership of the data volume, then runs the server as the node user
ENTRYPOINT ["/app/entrypoint.sh"]
CMD ["node", "server.js"]
