             DEVELOPER
                 |
                 v
               GITHUB
                 |
                 v
              JENKINS
             CI/CD PIPELINE
                 |
                 v
           DOCKER IMAGES
                 |
                 v
            AMAZON ECR
                 |
                 v
             AMAZON EKS
                 |
          +------+------+
          |      |      |
          v      v      v
        USER  PRODUCT  ORDER
       SERVICE SERVICE SERVICE
          |      |      |
          +------+------+
                 |
                 v
           MONGODB ATLAS


FRONTEND:
React Application → Amazon S3

API TRAFFIC:
Route 53 → ALB → Kubernetes Ingress → Backend Services
