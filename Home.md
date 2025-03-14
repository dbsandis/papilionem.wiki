To set up your first **AWS Lightsail WordPress site** using **papilionem.org** as your domain, follow these steps:

---

## **1. Set Up an AWS Lightsail WordPress Instance**
1. **Log in to [AWS Lightsail](https://lightsail.aws.amazon.com/)**  
   - Go to [AWS Lightsail](https://lightsail.aws.amazon.com/).
   - Click **Create Instance**.

2. **Choose Your Instance Location & OS**  
   - Select **AWS Region** (choose one close to your target audience).
   - Select **Instance Image** → Choose **Linux/Unix**.
   - Select **Blueprint** → Choose **WordPress**.

3. **Choose Your Plan**  
   - For small traffic sites, choose **$5/month (512MB RAM, 1vCPU, 20GB SSD)**.
   - For better performance, choose **$10/month (1GB RAM, 1vCPU, 40GB SSD)**.

4. **Name Your Instance**  
   - Example: `papilionem-wordpress`.

5. **Click Create Instance**  
   - Your WordPress instance will launch in a few minutes.

---

## **2. Get Your WordPress Admin Password**
1. Open your **Lightsail Dashboard**.
2. Click your **WordPress instance**.
3. Click the **Connect using SSH** button.
4. Run this command in the terminal:
   ```sh
   cat bitnami_application_password
   ```
5. Copy the password that appears.
6. Go to `http://<your-instance-public-IP>/wp-admin` and log in:
   - **Username:** `user`
   - **Password:** (Paste the copied password)

---

## **3. Assign Your Custom Domain (papilionem.org)**
1. **Go to AWS Lightsail Dashboard**.
2. Click on **Networking** > **Create Static IP**.
3. Attach the static IP to your instance.
4. **Go to your Domain Registrar (Route 53, GoDaddy, Namecheap, etc.).**
5. Update the **A Record**:
   - **Type:** A  
   - **Name:** `papilionem.org`  
   - **Value:** (Your Lightsail static IP)  

6. **Wait for DNS propagation (can take up to 24 hours).**

---

## **4. Install SSL (HTTPS) with Let’s Encrypt**
1. Open **SSH terminal** for your instance.
2. Run the following command:
   ```sh
   sudo /opt/bitnami/bncert-tool
   ```
3. Enter your domain:  
   ```
   papilionem.org www.papilionem.org
   ```
4. Confirm redirections (www to non-www or vice versa).
5. SSL will be automatically configured.

---

## **5. Customize WordPress to Match Reference Site**
1. **Log in to WordPress Dashboard** (`papilionem.org/wp-admin`).
2. **Install Astra Theme** (Fast & simple theme):
   - Go to **Appearance > Themes > Add New**.
   - Search for **Astra**, then click **Install & Activate**.
3. **Install Elementor (for easy page design)**:
   - Go to **Plugins > Add New**.
   - Search for **Elementor**, then **Install & Activate**.
4. **Create Homepage Similar to St. Paul Sober Living**:
   - Go to **Pages > Add New**.
   - Set title as **Home**.
   - Click **Edit with Elementor**.
   - Add **Hero Section** (like in reference site).
   - Add **About & Contact Info** sections.

---

## **6. Optimize for Speed & Security**
1. **Enable WordPress Caching**:
   - Install **WP Super Cache**.
2. **Use [Cloudflare](https://www.cloudflare.com/) for DNS & Security** (Optional but Recommended):
   - Signup at [Cloudflare](https://www.cloudflare.com/).
   - Add your domain.
   - Update Nameservers in Route 53/Registrar.
3. **Setup Automatic Backups in Lightsail**:
   - Go to **Lightsail Dashboard > Snapshots**.
   - Enable **automatic snapshots**.

---

## **7. Setup Business Email for Contact Forms**
Since you have **AWS WorkMail**, you need to:
1. Install **WP Mail SMTP Plugin** in WordPress.
2. Configure SMTP with AWS WorkMail SMTP credentials.
3. Install **Contact Form 7** or **WPForms** to create a contact form.

---

### 🎉 **Final Steps**
- **Test your website at `papilionem.org`**.
- **Promote your site** with Google My Business, SEO, and social media.

Would you like help setting up your WordPress pages to match the reference site? 🚀
