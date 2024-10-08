Welcome to the Project-1-Part2 wiki!




---

## Step 1: Create a Dockerfile

To containerize my static website, I first created a `Dockerfile` in my project directory.

 Here’s the content of my `Dockerfile`:

    ```Dockerfile
    # Use a base image with an HTTP server (Nginx in this case)
    FROM nginx:alpine

    # Copy website content to Nginx default directory
    COPY . /usr/share/nginx/html

    # Expose port 80 for web traffic
    EXPOSE 80

    # Start Nginx
    CMD ["nginx", "-g", "daemon off;"]
    ```

    The `Dockerfile` uses Nginx to serve my static website files.

3. **Screenshot:**  
     https://github.com/siddheshmore12/Project-1-Part2/blob/8139c40a0fa57fee259578023767d84b6b0184ae/ProjectSS/Dockerfile.png



---

## Step 2: Build the Docker Image

Next, I built my Docker image. Here's how I did it:

1. In the terminal, I navigated to the directory containing my `Dockerfile`:

    ```bash
    cd /path/to/your/project
    ```

2. Then, I built the Docker image:

    ```bash
    docker build -t my-static-site .
    ```

3. To confirm the image was created, I listed my Docker images:

    ```bash
    docker images
    ```

4. **Screenshot:**  
   (Add a screenshot of the `docker build` process and the output from `docker images`)

---

## Step 3: Test the Docker Image Locally

Before deploying the image on AWS, I tested it locally:

1. I ran the Docker container, exposing it on port 8080:

    ```bash
    docker run -d -p 8080:80 my-static-site
    ```

2. Then, I opened my browser and went to `http://localhost:8080` to see the site in action.

3. **Screenshot:**  
   (Add a screenshot of the running site in the browser)

---

## Step 4: Set Up AWS EC2

### 4.1 Launch an EC2 Instance

1. After logging into AWS, I went to the EC2 Dashboard and clicked **Launch Instance**.
2. I chose **Ubuntu Server 22.04 LTS** as the AMI.
3. I selected the **t2.micro** instance type to stay within the free tier.
4. I configured the security group to allow traffic on ports **80** (HTTP) and **22** (SSH).
5. After launching the instance, I connected to it using SSH:

    ```bash
    ssh -i /path/to/your-key.pem ubuntu@ec2-public-dns
    ```

6. **Screenshot:**  
   (Add screenshots of the EC2 instance setup and SSH connection here)

---

### 4.2 Install Docker on the EC2 Instance

Once connected to my EC2 instance, I installed Docker as follows:

1. First, I updated the package list:

    ```bash
    sudo apt-get update
    ```

2. Then, I installed Docker:

    ```bash
    sudo apt-get install -y docker.io
    ```

3. After installation, I started the Docker service:

    ```bash
    sudo systemctl start docker
    ```

4. I enabled Docker to start on boot:

    ```bash
    sudo systemctl enable docker
    ```

5. **Screenshot:**  
   (Add a screenshot of the Docker installation and service startup process)

---

## Step 5: Deploy Docker Container on EC2

### 5.1 Push Docker Image to Docker Hub

To deploy my Docker container on EC2, I first needed to push my Docker image to Docker Hub:

1. I logged into Docker Hub:

    ```bash
    docker login
    ```

2. Then, I tagged my Docker image and pushed it to Docker Hub:

    ```bash
    docker tag my-static-site my-dockerhub-username/my-static-site
    docker push my-dockerhub-username/my-static-site
    ```

3. **Screenshot:**  
   (Add a screenshot of the `docker push` process here)

### 5.2 Pull Docker Image on EC2

Next, I pulled the Docker image onto my EC2 instance:

1. On the EC2 instance, I pulled my Docker image from Docker Hub:

    ```bash
    sudo docker pull my-dockerhub-username/my-static-site
    ```

2. Then, I ran the Docker container, exposing it on port 80:

    ```bash
    sudo docker run -d -p 80:80 my-dockerhub-username/my-static-site
    ```

3. Finally, I accessed my website using the public IP of my EC2 instance:

    ```text
    http://ec2-public-ip
    ```

4. **Screenshot:**  
   (Add a screenshot of the website running at the EC2 public IP)

---

## Step 6: (Optional) Setting Up a Custom Domain

For a more professional setup, I also configured a custom domain for my site:

1. I purchased a domain and set up an A record pointing to the public IP of my EC2 instance.
2. After the DNS changes propagated, I was able to access my website using my custom domain.

---

## Conclusion

That's it! I've successfully built a Docker image for my static website and deployed it on an AWS EC2 instance. Now my site is accessible to the public.

---

## Troubleshooting

- **Issue: Docker container is not accessible**  
  Make sure the security group allows inbound traffic on port 80 (HTTP).
  
- **Issue: Docker image not found**  
  Verify that the image was correctly pushed to Docker Hub by checking your Docker Hub repository.

---

Feel free to modify or expand this guide to suit your needs.