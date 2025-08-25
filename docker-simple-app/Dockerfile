# Use official Nginx image
FROM nginx:alpine

# Remove default Nginx page
RUN rm /usr/share/nginx/html/*

# Copy your HTML page
COPY index.html /usr/share/nginx/html/index.html

# # Copy images if any
# COPY images/ /usr/share/nginx/html/images/

# Copy your image files into the Nginx default public folder
COPY kdb.jpg /usr/share/nginx/html/kdb.jpg
COPY etihad.jpg /usr/share/nginx/html/etihad.jpg
COPY pep.jpg /usr/share/nginx/html/pep.jpg
COPY haaland.jpg /usr/share/nginx/html/haaland.jpg
COPY ruben.jpg /usr/share/nginx/html/ruben.jpg
COPY foden.jpg /usr/share/nginx/html/foden.jpg

# Expose port 80
EXPOSE 80
