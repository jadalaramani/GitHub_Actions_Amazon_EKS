# GitHub_Actions_Amazon_EKS

## **1. Prerequisites**

* **AWS Account** with permissions for EKS, EC2, ECR, IAM, and S3.
* **GitHub Repository** for your application source code.
* **Terraform Installed** locally for infrastructure provisioning.
* **Docker Installed** locally for testing builds.
* **SonarQube Server** (can be on EC2 or external).
* **Slack Webhook URL** for notifications.
* **Trivy Installed** for image scanning.
* **NPM Installed** (Node.js application).

---

## **2. Infrastructure Setup with Terraform**

1. **Create Terraform modules** for:

   * **VPC and Subnets**
   * **EKS Cluster**
   * **Node Groups**
   * **Security Groups**
2. **Sample Terraform Commands**:

   ```bash
   terraform init
   terraform plan
   terraform apply
   ```
3. Output the **kubeconfig** for your EKS cluster:

   ```bash
   aws eks --region <region> update-kubeconfig --name <cluster_name>
   ```
4. Verify cluster:

   ```bash
   kubectl get nodes
   ```

---

## **3. GitHub Actions Runner on EC2 (Self-Hosted Runner)**

1. Launch an **EC2 instance** (Amazon Linux 2 or Ubuntu).
2. Install **GitHub Runner**:

   ```bash
   sudo apt update && sudo apt install -y curl tar
   curl -o actions-runner-linux-x64-2.312.0.tar.gz -L https://github.com/actions/runner/releases/latest/download/actions-runner-linux-x64-2.312.0.tar.gz
   tar xzf ./actions-runner-linux-x64-2.312.0.tar.gz
   ./config.sh --url https://github.com/<user>/<repo> --token <runner_token>
   ./svc.sh install
   ./svc.sh start
   ```
3. Verify the runner appears in **GitHub → Settings → Actions → Runners**.

---

## **4. GitHub Actions Workflow (build.yaml)**

Create `.github/workflows/build.yaml`:

```
https://github.com/jadalaramani/GitHub_Actions_Amazon_EKS/blob/main/.github/workflows/build.yaml
```

## **5. Docker & ECR Setup**

1. Create **ECR Repository**:

   ```bash
   aws ecr create-repository --repository-name my-app
   ```
2. Update your **deployment.yaml** with the ECR image URI:

   ```yaml
   spec:
     containers:
     - name: my-app
       image: <account_id>.dkr.ecr.<region>.amazonaws.com/my-app:${GITHUB_SHA}
   ```

---

## **6. SonarQube Integration**

* Deploy SonarQube on a separate EC2 or use SonarCloud.
* Set `SONARQUBE_URL` and `SONARQUBE_TOKEN` as GitHub **secrets**.

---

## **7. Slack Notifications**

* Create a Slack App and **Incoming Webhook URL**.
* Store URL in GitHub Secrets as `SLACK_WEBHOOK`.

---

## **8. Trivy Image Scan**

Install Trivy on your EC2 runner:

```bash
sudo apt install wget apt-transport-https gnupg lsb-release
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | sudo apt-key add -
echo deb https://aquasecurity.github.io/trivy-repo/deb stable main | sudo tee -a /etc/apt/sources.list.d/trivy.list
sudo apt update && sudo apt install trivy
```

---

## **9. Deploy to EKS**

Apply Kubernetes manifests:

```bash
kubectl apply -f k8s/
kubectl rollout status deployment/my-app
```

---

## **10. Verification**

* **Slack** should receive notifications.
* **SonarQube** should display analysis.
* Check your **EKS service** endpoint to confirm the deployment is live:

  ```bash
  kubectl get svc
  ```
