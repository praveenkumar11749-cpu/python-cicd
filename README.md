# CI/CD Pipeline for a Python Application

GitHub Actions, Python, Docker, AWS ECR, Amazon EKS.

Pull requests run tests. Pushes to `main` also build the image, push it to ECR and deploy to EKS.

## Run locally

    pip install -r requirements.txt
    python -m pytest
    docker build -t python-app .
    docker run -p 8080:5000 python-app
    curl http://localhost:8080/

## AWS setup (region ap-south-1)

1. `aws ecr create-repository --repository-name python-app --region ap-south-1`
2. Create an EKS cluster named `python-app-cluster` with worker nodes.
3. Add GitHub as an IAM OIDC provider and create a role limited to this repository's `main` branch.
4. Allow the role to push to the ECR repository and call `eks:DescribeCluster`.
5. Give the role cluster access with an EKS access entry.
6. Save the role ARN as the GitHub secret `AWS_ROLE_ARN`.

EKS, nodes and load balancers cost money. Delete the Service, then the cluster, when finished.
