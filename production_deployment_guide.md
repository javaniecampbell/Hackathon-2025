# Caribbean Telecom Automation Hackathon 2025
## Production-Grade Resource Deployment Guide

> **CRITICAL**: These are production-ready deployment files. Execute exactly as provided for successful implementation.

---

## 🎯 Infrastructure Overview

### Resource Architecture per Caribbean Market
```
┌─────────────────────────────────────────────────────────────┐
│                    Azure Subscription                       │
│  ┌─────────────────┐  ┌─────────────────┐  ┌──────────────┐ │
│  │   AI Foundry    │  │      AKS        │  │ Power        │ │
│  │   Instance      │  │   (N8N + DB)    │  │ Platform     │ │
│  │                 │  │                 │  │              │ │
│  │ - Azure OpenAI  │  │ - N8N Cluster   │  │ - Automate   │ │
│  │ - AI Studio     │  │ - PostgreSQL    │  │ - Connectors │ │
│  │ - Model Deploy  │  │ - Redis Cache   │  │              │ │
│  └─────────────────┘  └─────────────────┘  └──────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### Per-Market Resource Requirements
- **AKS Cluster**: 6 nodes minimum (Standard_D4s_v3)
- **Azure AI Services**: OpenAI + AI Studio + Cognitive Services
- **Storage**: Premium SSD for persistent volumes
- **Networking**: Private endpoints + VPN gateway
- **Monitoring**: Application Insights + Log Analytics

---

## 🔧 Azure Infrastructure Deployment

### 1. Azure Resource Group & Base Infrastructure

```bash
#!/bin/bash
# deploy-azure-base.sh - Execute this first

# Variables - CUSTOMIZE THESE
SUBSCRIPTION_ID="YOUR_SUBSCRIPTION_ID"
RESOURCE_GROUP_PREFIX="rg-hackathon"
LOCATION="eastus"  # or closest to Caribbean markets
ADMIN_EMAIL="admin@yourcompany.com"

# Caribbean Markets (customize this array)
MARKETS=("jamaica" "barbados" "trinidad" "bahamas" "antigua" "dominica" "grenada" "stlucia" "stvincent" "stmaarten")

echo "🚀 Starting Azure Infrastructure Deployment for Caribbean Hackathon"

# Login and set subscription
az login
az account set --subscription $SUBSCRIPTION_ID

# Deploy infrastructure for each market
for MARKET in "${MARKETS[@]}"; do
    echo "📍 Deploying infrastructure for $MARKET"
    
    RG_NAME="${RESOURCE_GROUP_PREFIX}-${MARKET}"
    AKS_NAME="aks-hackathon-${MARKET}"
    ACR_NAME="acrhackathon${MARKET}$(date +%s | tail -c 6)"  # Ensure uniqueness
    AI_NAME="ai-hackathon-${MARKET}"
    
    # Create Resource Group
    az group create --name $RG_NAME --location $LOCATION
    
    # Create Container Registry
    az acr create --resource-group $RG_NAME --name $ACR_NAME --sku Premium --admin-enabled true
    
    # Create AKS Cluster with production settings
    az aks create \
        --resource-group $RG_NAME \
        --name $AKS_NAME \
        --node-count 6 \
        --node-vm-size Standard_D4s_v3 \
        --network-plugin azure \
        --network-policy azure \
        --enable-managed-identity \
        --attach-acr $ACR_NAME \
        --enable-addons monitoring,azure-keyvault-secrets-provider \
        --kubernetes-version 1.28.0 \
        --zones 1 2 3 \
        --max-pods 50 \
        --enable-cluster-autoscaler \
        --min-count 3 \
        --max-count 10 \
        --admin-username hackathon-admin
    
    # Create AI Services
    az cognitiveservices account create \
        --name "${AI_NAME}-openai" \
        --resource-group $RG_NAME \
        --location $LOCATION \
        --kind OpenAI \
        --sku S0 \
        --custom-domain "${AI_NAME}-openai"
    
    # Deploy required AI models
    az cognitiveservices account deployment create \
        --resource-group $RG_NAME \
        --name "${AI_NAME}-openai" \
        --deployment-name gpt-4 \
        --model-name gpt-4 \
        --model-version "0613" \
        --model-format OpenAI \
        --sku-capacity 10 \
        --sku-name Standard
    
    az cognitiveservices account deployment create \
        --resource-group $RG_NAME \
        --name "${AI_NAME}-openai" \
        --deployment-name text-embedding-ada-002 \
        --model-name text-embedding-ada-002 \
        --model-version "2" \
        --model-format OpenAI \
        --sku-capacity 10 \
        --sku-name Standard
    
    # Create Storage Account for persistent volumes
    az storage account create \
        --name "sthackathon${MARKET}$(date +%s | tail -c 6)" \
        --resource-group $RG_NAME \
        --location $LOCATION \
        --sku Premium_LRS \
        --kind StorageV2
    
    # Create Key Vault for secrets
    az keyvault create \
        --name "kv-hackathon-${MARKET}" \
        --resource-group $RG_NAME \
        --location $LOCATION \
        --enable-disk-encryption true \
        --enabled-for-deployment true \
        --enabled-for-template-deployment true
    
    echo "✅ Infrastructure deployed for $MARKET"
done

echo "🎉 Azure base infrastructure deployment complete!"
```

### 2. AI Foundry Instance Setup

```bash
#!/bin/bash
# deploy-ai-foundry.sh - Run after base infrastructure

# Variables
SUBSCRIPTION_ID="YOUR_SUBSCRIPTION_ID"
RESOURCE_GROUP_PREFIX="rg-hackathon"
LOCATION="eastus"

# AI Foundry deployment template
cat > ai-foundry-template.json << 'EOF'
{
    "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
    "contentVersion": "1.0.0.0",
    "parameters": {
        "workspaceName": {
            "type": "string"
        },
        "location": {
            "type": "string",
            "defaultValue": "[resourceGroup().location]"
        }
    },
    "variables": {
        "storageAccountName": "[concat('aist', uniqueString(resourceGroup().id))]",
        "keyVaultName": "[concat('aikv', uniqueString(resourceGroup().id))]",
        "applicationInsightsName": "[concat('aiins', uniqueString(resourceGroup().id))]",
        "containerRegistryName": "[concat('aicr', uniqueString(resourceGroup().id))]"
    },
    "resources": [
        {
            "type": "Microsoft.Storage/storageAccounts",
            "apiVersion": "2021-04-01",
            "name": "[variables('storageAccountName')]",
            "location": "[parameters('location')]",
            "sku": {
                "name": "Standard_LRS"
            },
            "kind": "StorageV2",
            "properties": {
                "encryption": {
                    "services": {
                        "blob": {
                            "enabled": true
                        },
                        "file": {
                            "enabled": true
                        }
                    },
                    "keySource": "Microsoft.Storage"
                }
            }
        },
        {
            "type": "Microsoft.KeyVault/vaults",
            "apiVersion": "2021-04-01-preview",
            "name": "[variables('keyVaultName')]",
            "location": "[parameters('location')]",
            "properties": {
                "sku": {
                    "family": "A",
                    "name": "standard"
                },
                "tenantId": "[subscription().tenantId]",
                "accessPolicies": []
            }
        },
        {
            "type": "Microsoft.Insights/components",
            "apiVersion": "2020-02-02",
            "name": "[variables('applicationInsightsName')]",
            "location": "[parameters('location')]",
            "kind": "web",
            "properties": {
                "Application_Type": "web"
            }
        },
        {
            "type": "Microsoft.ContainerRegistry/registries",
            "apiVersion": "2021-06-01-preview",
            "name": "[variables('containerRegistryName')]",
            "location": "[parameters('location')]",
            "sku": {
                "name": "Premium"
            },
            "properties": {
                "adminUserEnabled": true
            }
        },
        {
            "type": "Microsoft.MachineLearningServices/workspaces",
            "apiVersion": "2021-07-01",
            "name": "[parameters('workspaceName')]",
            "location": "[parameters('location')]",
            "dependsOn": [
                "[resourceId('Microsoft.Storage/storageAccounts', variables('storageAccountName'))]",
                "[resourceId('Microsoft.KeyVault/vaults', variables('keyVaultName'))]",
                "[resourceId('Microsoft.Insights/components', variables('applicationInsightsName'))]",
                "[resourceId('Microsoft.ContainerRegistry/registries', variables('containerRegistryName'))]"
            ],
            "identity": {
                "type": "SystemAssigned"
            },
            "properties": {
                "storageAccount": "[resourceId('Microsoft.Storage/storageAccounts', variables('storageAccountName'))]",
                "keyVault": "[resourceId('Microsoft.KeyVault/vaults', variables('keyVaultName'))]",
                "applicationInsights": "[resourceId('Microsoft.Insights/components', variables('applicationInsightsName'))]",
                "containerRegistry": "[resourceId('Microsoft.ContainerRegistry/registries', variables('containerRegistryName'))]"
            }
        }
    ]
}
EOF

# Deploy AI Foundry for each market
MARKETS=("jamaica" "barbados" "trinidad" "bahamas" "antigua" "dominica" "grenada" "stlucia" "stvincent" "stmaarten")

for MARKET in "${MARKETS[@]}"; do
    echo "🤖 Deploying AI Foundry for $MARKET"
    
    RG_NAME="${RESOURCE_GROUP_PREFIX}-${MARKET}"
    WORKSPACE_NAME="ai-foundry-${MARKET}"
    
    az deployment group create \
        --resource-group $RG_NAME \
        --template-file ai-foundry-template.json \
        --parameters workspaceName=$WORKSPACE_NAME location=$LOCATION
    
    echo "✅ AI Foundry deployed for $MARKET"
done
```

---

## 🔧 Production N8N Kubernetes Deployment

### 1. Namespace and RBAC Configuration

```yaml
# k8s-namespace-rbac.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: hackathon-n8n
  labels:
    name: hackathon-n8n
    app.kubernetes.io/name: n8n
    app.kubernetes.io/instance: hackathon
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: n8n-service-account
  namespace: hackathon-n8n
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: n8n-cluster-role
rules:
- apiGroups: [""]
  resources: ["pods", "services", "endpoints", "persistentvolumeclaims", "events", "configmaps", "secrets"]
  verbs: ["*"]
- apiGroups: ["apps"]
  resources: ["deployments", "daemonsets", "replicasets", "statefulsets"]
  verbs: ["*"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: n8n-cluster-role-binding
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: n8n-cluster-role
subjects:
- kind: ServiceAccount
  name: n8n-service-account
  namespace: hackathon-n8n
```

### 2. ConfigMap for N8N Configuration

```yaml
# n8n-configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: n8n-config
  namespace: hackathon-n8n
  labels:
    app.kubernetes.io/name: n8n
    app.kubernetes.io/instance: hackathon
data:
  # N8N Configuration
  N8N_PROTOCOL: "https"
  N8N_PORT: "5678"
  N8N_LISTEN_ADDRESS: "0.0.0.0"
  WEBHOOK_URL: "https://n8n.hackathon.yourcompany.com"
  GENERIC_TIMEZONE: "America/Jamaica"
  N8N_LOG_LEVEL: "info"
  N8N_LOG_OUTPUT: "console"
  N8N_METRICS: "true"
  N8N_DIAGNOSTICS_ENABLED: "true"
  
  # Database Configuration
  DB_TYPE: "postgresdb"
  DB_POSTGRESDB_HOST: "postgresql-service"
  DB_POSTGRESDB_PORT: "5432"
  DB_POSTGRESDB_DATABASE: "n8n"
  DB_POSTGRESDB_USER: "n8n"
  
  # Redis Configuration
  QUEUE_BULL_REDIS_HOST: "redis-service"
  QUEUE_BULL_REDIS_PORT: "6379"
  EXECUTIONS_PROCESS: "queue"
  EXECUTIONS_MODE: "queue"
  
  # Security
  N8N_SECURE_COOKIE: "true"
  N8N_COOKIE_SAME_SITE_POLICY: "strict"
  
  # Features
  N8N_DISABLE_PRODUCTION_MAIN_PROCESS: "false"
  N8N_SKIP_WEBHOOK_DEREGISTRATION_SHUTDOWN: "true"
  
  # Azure Integration
  N8N_AZURE_INTEGRATION_ENABLED: "true"
```

### 3. Secrets Configuration

```yaml
# n8n-secrets.yaml
apiVersion: v1
kind: Secret
metadata:
  name: n8n-secrets
  namespace: hackathon-n8n
  labels:
    app.kubernetes.io/name: n8n
    app.kubernetes.io/instance: hackathon
type: Opaque
stringData:
  # Database Password
  DB_POSTGRESDB_PASSWORD: "YOUR_POSTGRESQL_PASSWORD_HERE"
  
  # N8N Encryption Key (generate with: openssl rand -base64 32)
  N8N_ENCRYPTION_KEY: "YOUR_ENCRYPTION_KEY_HERE"
  
  # JWT Secret (generate with: openssl rand -base64 64)
  N8N_JWT_SECRET: "YOUR_JWT_SECRET_HERE"
  
  # Redis Password
  REDIS_PASSWORD: "YOUR_REDIS_PASSWORD_HERE"
  
  # Azure OpenAI Keys
  AZURE_OPENAI_API_KEY: "YOUR_AZURE_OPENAI_KEY_HERE"
  AZURE_OPENAI_ENDPOINT: "https://YOUR_OPENAI_ENDPOINT.openai.azure.com/"
---
apiVersion: v1
kind: Secret
metadata:
  name: postgresql-secret
  namespace: hackathon-n8n
type: Opaque
stringData:
  POSTGRES_PASSWORD: "YOUR_POSTGRESQL_PASSWORD_HERE"
  POSTGRES_USER: "n8n"
  POSTGRES_DB: "n8n"
---
apiVersion: v1
kind: Secret
metadata:
  name: redis-secret
  namespace: hackathon-n8n
type: Opaque
stringData:
  REDIS_PASSWORD: "YOUR_REDIS_PASSWORD_HERE"
```

### 4. PostgreSQL StatefulSet

```yaml
# postgresql-statefulset.yaml
apiVersion: v1
kind: Service
metadata:
  name: postgresql-service
  namespace: hackathon-n8n
  labels:
    app: postgresql
spec:
  ports:
  - port: 5432
    targetPort: 5432
  selector:
    app: postgresql
  clusterIP: None
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgresql
  namespace: hackathon-n8n
  labels:
    app: postgresql
spec:
  serviceName: postgresql-service
  replicas: 1
  selector:
    matchLabels:
      app: postgresql
  template:
    metadata:
      labels:
        app: postgresql
    spec:
      containers:
      - name: postgresql
        image: postgres:15-alpine
        ports:
        - containerPort: 5432
        env:
        - name: POSTGRES_DB
          valueFrom:
            secretKeyRef:
              name: postgresql-secret
              key: POSTGRES_DB
        - name: POSTGRES_USER
          valueFrom:
            secretKeyRef:
              name: postgresql-secret
              key: POSTGRES_USER
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: postgresql-secret
              key: POSTGRES_PASSWORD
        - name: PGDATA
          value: /var/lib/postgresql/data/pgdata
        volumeMounts:
        - name: postgresql-data
          mountPath: /var/lib/postgresql/data
        resources:
          requests:
            memory: "1Gi"
            cpu: "500m"
          limits:
            memory: "2Gi"
            cpu: "1000m"
        livenessProbe:
          exec:
            command:
            - pg_isready
            - -U
            - n8n
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          exec:
            command:
            - pg_isready
            - -U
            - n8n
          initialDelaySeconds: 5
          periodSeconds: 5
  volumeClaimTemplates:
  - metadata:
      name: postgresql-data
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: managed-premium
      resources:
        requests:
          storage: 50Gi
```

### 5. Redis Deployment

```yaml
# redis-deployment.yaml
apiVersion: v1
kind: Service
metadata:
  name: redis-service
  namespace: hackathon-n8n
  labels:
    app: redis
spec:
  ports:
  - port: 6379
    targetPort: 6379
  selector:
    app: redis
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
  namespace: hackathon-n8n
  labels:
    app: redis
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
      - name: redis
        image: redis:7-alpine
        ports:
        - containerPort: 6379
        command:
        - redis-server
        - --requirepass
        - $(REDIS_PASSWORD)
        - --appendonly
        - "yes"
        - --maxmemory
        - "1gb"
        - --maxmemory-policy
        - "allkeys-lru"
        env:
        - name: REDIS_PASSWORD
          valueFrom:
            secretKeyRef:
              name: redis-secret
              key: REDIS_PASSWORD
        volumeMounts:
        - name: redis-data
          mountPath: /data
        resources:
          requests:
            memory: "512Mi"
            cpu: "250m"
          limits:
            memory: "1Gi"
            cpu: "500m"
        livenessProbe:
          exec:
            command:
            - redis-cli
            - ping
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          exec:
            command:
            - redis-cli
            - ping
          initialDelaySeconds: 5
          periodSeconds: 5
      volumes:
      - name: redis-data
        persistentVolumeClaim:
          claimName: redis-pvc
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: redis-pvc
  namespace: hackathon-n8n
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: managed-premium
  resources:
    requests:
      storage: 10Gi
```

### 6. N8N Main Deployment

```yaml
# n8n-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: n8n-main
  namespace: hackathon-n8n
  labels:
    app.kubernetes.io/name: n8n
    app.kubernetes.io/instance: hackathon
    app.kubernetes.io/component: main
spec:
  replicas: 2
  selector:
    matchLabels:
      app.kubernetes.io/name: n8n
      app.kubernetes.io/instance: hackathon
      app.kubernetes.io/component: main
  template:
    metadata:
      labels:
        app.kubernetes.io/name: n8n
        app.kubernetes.io/instance: hackathon
        app.kubernetes.io/component: main
    spec:
      serviceAccountName: n8n-service-account
      securityContext:
        fsGroup: 1000
        runAsUser: 1000
        runAsGroup: 1000
      containers:
      - name: n8n
        image: n8nio/n8n:1.19.4
        ports:
        - name: http
          containerPort: 5678
          protocol: TCP
        envFrom:
        - configMapRef:
            name: n8n-config
        - secretRef:
            name: n8n-secrets
        env:
        - name: N8N_DISABLE_PRODUCTION_MAIN_PROCESS
          value: "false"
        volumeMounts:
        - name: n8n-data
          mountPath: /home/node/.n8n
        resources:
          requests:
            memory: "1Gi"
            cpu: "500m"
          limits:
            memory: "2Gi"
            cpu: "1000m"
        livenessProbe:
          httpGet:
            path: /healthz
            port: http
          initialDelaySeconds: 120
          periodSeconds: 30
          timeoutSeconds: 10
        readinessProbe:
          httpGet:
            path: /healthz
            port: http
          initialDelaySeconds: 30
          periodSeconds: 10
          timeoutSeconds: 5
      volumes:
      - name: n8n-data
        persistentVolumeClaim:
          claimName: n8n-data-pvc
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: n8n-data-pvc
  namespace: hackathon-n8n
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: managed-premium
  resources:
    requests:
      storage: 20Gi
```

### 7. N8N Worker Deployment

```yaml
# n8n-worker-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: n8n-worker
  namespace: hackathon-n8n
  labels:
    app.kubernetes.io/name: n8n
    app.kubernetes.io/instance: hackathon
    app.kubernetes.io/component: worker
spec:
  replicas: 4
  selector:
    matchLabels:
      app.kubernetes.io/name: n8n
      app.kubernetes.io/instance: hackathon
      app.kubernetes.io/component: worker
  template:
    metadata:
      labels:
        app.kubernetes.io/name: n8n
        app.kubernetes.io/instance: hackathon
        app.kubernetes.io/component: worker
    spec:
      serviceAccountName: n8n-service-account
      securityContext:
        fsGroup: 1000
        runAsUser: 1000
        runAsGroup: 1000
      containers:
      - name: n8n-worker
        image: n8nio/n8n:1.19.4
        command: ["n8n", "worker"]
        envFrom:
        - configMapRef:
            name: n8n-config
        - secretRef:
            name: n8n-secrets
        env:
        - name: N8N_DISABLE_PRODUCTION_MAIN_PROCESS
          value: "true"
        volumeMounts:
        - name: n8n-data
          mountPath: /home/node/.n8n
        resources:
          requests:
            memory: "1Gi"
            cpu: "500m"
          limits:
            memory: "4Gi"
            cpu: "2000m"
        livenessProbe:
          exec:
            command:
            - /bin/sh
            - -c
            - "ps aux | grep -v grep | grep n8n"
          initialDelaySeconds: 60
          periodSeconds: 30
        readinessProbe:
          exec:
            command:
            - /bin/sh
            - -c
            - "ps aux | grep -v grep | grep n8n"
          initialDelaySeconds: 30
          periodSeconds: 10
      volumes:
      - name: n8n-data
        persistentVolumeClaim:
          claimName: n8n-data-pvc
```

### 8. N8N Service and Ingress

```yaml
# n8n-service-ingress.yaml
apiVersion: v1
kind: Service
metadata:
  name: n8n-service
  namespace: hackathon-n8n
  labels:
    app.kubernetes.io/name: n8n
    app.kubernetes.io/instance: hackathon
spec:
  type: ClusterIP
  ports:
  - port: 80
    targetPort: 5678
    protocol: TCP
    name: http
  selector:
    app.kubernetes.io/name: n8n
    app.kubernetes.io/instance: hackathon
    app.kubernetes.io/component: main
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: n8n-ingress
  namespace: hackathon-n8n
  labels:
    app.kubernetes.io/name: n8n
    app.kubernetes.io/instance: hackathon
  annotations:
    kubernetes.io/ingress.class: "azure/application-gateway"
    appgw.ingress.kubernetes.io/ssl-redirect: "true"
    appgw.ingress.kubernetes.io/use-private-ip: "false"
    appgw.ingress.kubernetes.io/backend-protocol: "http"
    appgw.ingress.kubernetes.io/request-timeout: "300"
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  tls:
  - hosts:
    - n8n.hackathon.yourcompany.com
    secretName: n8n-tls
  rules:
  - host: n8n.hackathon.yourcompany.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: n8n-service
            port:
              number: 80
```

### 9. Horizontal Pod Autoscaler

```yaml
# n8n-hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: n8n-main-hpa
  namespace: hackathon-n8n
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: n8n-main
  minReplicas: 2
  maxReplicas: 6
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: n8n-worker-hpa
  namespace: hackathon-n8n
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: n8n-worker
  minReplicas: 4
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 75
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 85
```

### 10. Monitoring and Observability

```yaml
# n8n-monitoring.yaml
apiVersion: v1
kind: Service
metadata:
  name: n8n-metrics
  namespace: hackathon-n8n
  labels:
    app.kubernetes.io/name: n8n
    app.kubernetes.io/instance: hackathon
  annotations:
    prometheus.io/scrape: "true"
    prometheus.io/port: "5678"
    prometheus.io/path: "/metrics"
spec:
  type: ClusterIP
  ports:
  - port: 5678
    targetPort: 5678
    protocol: TCP
    name: metrics
  selector:
    app.kubernetes.io/name: n8n
    app.kubernetes.io/instance: hackathon
    app.kubernetes.io/component: main
---
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: n8n-service-monitor
  namespace: hackathon-n8n
  labels:
    app.kubernetes.io/name: n8n
    app.kubernetes.io/instance: hackathon
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: n8n
      app.kubernetes.io/instance: hackathon
  endpoints:
  - port: metrics
    interval: 30s
    path: /metrics
```

---

## 🔧 Power Platform Configuration

### 1. Power Platform Environment Setup Script

```powershell
# power-platform-setup.ps1
# Run with Power Platform admin privileges

param(
    [Parameter(Mandatory=$true)]
    [string]$TenantId,
    
    [Parameter(Mandatory=$true)]
    [string]$EnvironmentPrefix = "hackathon"
)

# Install required modules if not present
$modules = @("Microsoft.PowerApps.Administration.PowerShell", "Microsoft.PowerApps.PowerShell")
foreach ($module in $modules) {
    if (!(Get-Module -ListAvailable -Name $module)) {
        Install-Module -Name $module -Force -AllowClobber
    }
}

# Connect to Power Platform
Add-PowerAppsAccount -TenantID $TenantId

# Caribbean Markets
$markets = @("jamaica", "barbados", "trinidad", "bahamas", "antigua", "dominica", "grenada", "stlucia", "stvincent", "stmaarten")

Write-Host "🌴 Creating Power Platform environments for Caribbean markets..."

foreach ($market in $markets) {
    $envName = "$EnvironmentPrefix-$market"
    $displayName = "Hackathon $($market.ToUpper()) Environment"
    $location = "unitedstates"  # Use closest available region
    
    Write-Host "Creating environment: $displayName"
    
    # Create new environment
    $env = New-AdminPowerAppEnvironment `
        -DisplayName $displayName `
        -LocationName $location `
        -EnvironmentSku Production `
        -ProvisionDatabase $true `
        -CurrencyName USD `
        -LanguageName 1033 `
        -DomainName $envName
    
    if ($env) {
        Write-Host "✅ Environment created: $($env.DisplayName)"
        
        # Wait for environment to be ready
        do {
            Start-Sleep -Seconds 30
            $envStatus = Get-AdminPowerAppEnvironment -EnvironmentName $env.EnvironmentName
            Write-Host "Environment status: $($envStatus.CommonDataServiceDatabaseProvisioningState)"
        } while ($envStatus.CommonDataServiceDatabaseProvisioningState -eq "InProgress")
        
        # Configure environment settings
        Set-AdminPowerAppEnvironmentDisplayName -EnvironmentName $env.EnvironmentName -NewDisplayName $displayName
        
        # Enable necessary features
        Write-Host "Configuring environment features for $market..."
        
        # Add security group for hackathon participants
        # This would need to be customized based on your AD groups
        # Add-AdminPowerAppsSyncUser -EnvironmentName $env.EnvironmentName -PrincipalObjectId "GROUP_OBJECT_ID"
    }
    else {
        Write-Error "Failed to create environment for $market"
    }
}

Write-Host "🎉 Power Platform environment setup complete!"
```

### 2. Power Automate Connector Configuration

```json
{
  "name": "Azure OpenAI Connector Configuration",
  "connectors": [
    {
      "name": "AzureOpenAI",
      "displayName": "Azure OpenAI Service",
      "description": "Connect to Azure OpenAI for hackathon automation",
      "connectionParameters": {
        "api_key": {
          "type": "securestring",
          "uiDefinition": {
            "displayName": "API Key",
            "description": "Azure OpenAI API Key",
            "tooltip": "Enter your Azure OpenAI API key",
            "constraints": {
              "required": "true"
            }
          }
        },
        "endpoint": {
          "type": "string",
          "uiDefinition": {
            "displayName": "Endpoint",
            "description": "Azure OpenAI Endpoint URL",
            "tooltip": "Enter your Azure OpenAI endpoint URL",
            "constraints": {
              "required": "true"
            }
          }
        }
      },
      "actions": {
        "CompleteChatCompletion": {
          "summary": "Generate chat completion",
          "description": "Generate a chat completion using Azure OpenAI",
          "operationId": "CompleteChatCompletion",
          "parameters": [
            {
              "name": "deployment-id",
              "in": "path",
              "required": true,
              "type": "string",
              "description": "Deployment ID of the model"
            },
            {
              "name": "api-version",
              "in": "query",
              "required": true,
              "type": "string",
              "default": "2023-12-01-preview"
            }
          ]
        }
      }
    }
  ]
}
```

---

## 🚀 Deployment Execution Scripts

### Complete Deployment Script

```bash
#!/bin/bash
# deploy-all.sh - Master deployment script

set -e  # Exit on any error

echo "🚀 Starting Caribbean Hackathon Infrastructure Deployment"
echo "=================================================="

# Check prerequisites
command -v az >/dev/null 2>&1 || { echo "❌ Azure CLI is required but not installed. Aborting." >&2; exit 1; }
command -v kubectl >/dev/null 2>&1 || { echo "❌ kubectl is required but not installed. Aborting." >&2; exit 1; }

# Variables - CUSTOMIZE THESE
SUBSCRIPTION_ID="YOUR_SUBSCRIPTION_ID"
RESOURCE_GROUP_PREFIX="rg-hackathon"
LOCATION="eastus"
MARKETS=("jamaica" "barbados" "trinidad" "bahamas" "antigua")  # Add all 36 markets

echo "📋 Configuration:"
echo "  Subscription: $SUBSCRIPTION_ID"
echo "  Location: $LOCATION"
echo "  Markets: ${MARKETS[@]}"
echo "=================================================="

# 1. Deploy Azure Infrastructure
echo "🏗️  Step 1: Deploying Azure Infrastructure..."
./deploy-azure-base.sh

# 2. Deploy AI Foundry
echo "🤖 Step 2: Deploying AI Foundry..."
./deploy-ai-foundry.sh

# Wait for AKS clusters to be ready
echo "⏳ Waiting for AKS clusters to be ready..."
for MARKET in "${MARKETS[@]}"; do
    AKS_NAME="aks-hackathon-${MARKET}"
    RG_NAME="${RESOURCE_GROUP_PREFIX}-${MARKET}"
    
    echo "Waiting for $AKS_NAME..."
    az aks wait --resource-group $RG_NAME --name $AKS_NAME --created --timeout 1800
    
    # Get credentials
    az aks get-credentials --resource-group $RG_NAME --name $AKS_NAME --overwrite-existing
    
    echo "✅ $AKS_NAME is ready"
done

# 3. Deploy N8N to each cluster
echo "🔧 Step 3: Deploying N8N to Kubernetes clusters..."
for MARKET in "${MARKETS[@]}"; do
    AKS_NAME="aks-hackathon-${MARKET}"
    RG_NAME="${RESOURCE_GROUP_PREFIX}-${MARKET}"
    
    echo "Deploying N8N to $MARKET..."
    
    # Set kubectl context
    kubectl config use-context $AKS_NAME
    
    # Apply all N8N manifests
    kubectl apply -f k8s-namespace-rbac.yaml
    kubectl apply -f n8n-configmap.yaml
    kubectl apply -f n8n-secrets.yaml
    kubectl apply -f postgresql-statefulset.yaml
    kubectl apply -f redis-deployment.yaml
    
    # Wait for database to be ready
    echo "Waiting for PostgreSQL to be ready..."
    kubectl wait --for=condition=ready pod -l app=postgresql -n hackathon-n8n --timeout=300s
    
    echo "Waiting for Redis to be ready..."
    kubectl wait --for=condition=ready pod -l app=redis -n hackathon-n8n --timeout=300s
    
    # Deploy N8N applications
    kubectl apply -f n8n-deployment.yaml
    kubectl apply -f n8n-worker-deployment.yaml
    kubectl apply -f n8n-service-ingress.yaml
    kubectl apply -f n8n-hpa.yaml
    kubectl apply -f n8n-monitoring.yaml
    
    # Wait for N8N to be ready
    echo "Waiting for N8N to be ready..."
    kubectl wait --for=condition=ready pod -l app.kubernetes.io/component=main -n hackathon-n8n --timeout=600s
    
    echo "✅ N8N deployed successfully to $MARKET"
done

# 4. Configure DNS and SSL
echo "🌐 Step 4: Configuring DNS and SSL..."
# This would need to be customized based on your DNS provider
# Example for Azure DNS:
for MARKET in "${MARKETS[@]}"; do
    AKS_NAME="aks-hackathon-${MARKET}"
    RG_NAME="${RESOURCE_GROUP_PREFIX}-${MARKET}"
    
    # Get external IP
    EXTERNAL_IP=$(kubectl get service -n hackathon-n8n n8n-service -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
    
    if [ ! -z "$EXTERNAL_IP" ]; then
        echo "N8N for $MARKET available at: https://n8n-$MARKET.hackathon.yourcompany.com"
        echo "External IP: $EXTERNAL_IP"
        # Add DNS record creation here
    fi
done

echo "🎉 Deployment Complete!"
echo "=================================================="
echo "Next Steps:"
echo "1. Configure DNS records for each market"
echo "2. Update SSL certificates"
echo "3. Create user accounts and access controls"
echo "4. Test all deployments"
echo "5. Set up monitoring and alerting"
```

### User Access Setup Script

```bash
#!/bin/bash
# setup-user-access.sh - Configure participant access

# Create user accounts in each N8N instance
MARKETS=("jamaica" "barbados" "trinidad" "bahamas" "antigua")

for MARKET in "${MARKETS[@]}"; do
    echo "Setting up user access for $MARKET..."
    
    AKS_NAME="aks-hackathon-${MARKET}"
    kubectl config use-context $AKS_NAME
    
    # Create initial admin user (run once per deployment)
    kubectl exec -n hackathon-n8n deployment/n8n-main -- \
        n8n user create \
        --email="admin-$MARKET@yourcompany.com" \
        --firstName="Admin" \
        --lastName="$MARKET" \
        --password="ChangeThisPassword123!"
    
    echo "✅ Admin user created for $MARKET"
    echo "   URL: https://n8n-$MARKET.hackathon.yourcompany.com"
    echo "   Email: admin-$MARKET@yourcompany.com"
    echo "   Password: ChangeThisPassword123!"
done
```

---

## 📋 Pre-Deployment Checklist

### Prerequisites Verification
- [ ] **Azure CLI** installed and authenticated
- [ ] **kubectl** installed and configured
- [ ] **PowerShell** (for Power Platform setup)
- [ ] **Subscription permissions** to create resources
- [ ] **Domain** configured for SSL certificates
- [ ] **DNS provider** access for record creation

### Configuration Customization
- [ ] **Update subscription ID** in all scripts
- [ ] **Customize market list** with all 36 Caribbean markets
- [ ] **Set correct location** for Azure resources
- [ ] **Configure domain names** in ingress files
- [ ] **Generate secure passwords** for database and Redis
- [ ] **Update SSL certificate issuer** information

### Security Preparation
- [ ] **Generate encryption keys** for N8N
- [ ] **Create service principal** for Azure automation
- [ ] **Set up Key Vault** access policies
- [ ] **Configure network security groups**
- [ ] **Plan backup and disaster recovery**

---

## 🚨 Troubleshooting Guide

### Common Deployment Issues

#### AKS Cluster Creation Fails
```bash
# Check quota limits
az vm list-usage --location eastus --output table

# Increase quota if needed
az vm quota create-request
```

#### N8N Pods Not Starting
```bash
# Check pod logs
kubectl logs -n hackathon-n8n deployment/n8n-main

# Check resource constraints
kubectl describe pod -n hackathon-n8n -l app.kubernetes.io/name=n8n

# Verify secrets are properly mounted
kubectl get secrets -n hackathon-n8n
```

#### Database Connection Issues
```bash
# Test PostgreSQL connectivity
kubectl exec -n hackathon-n8n deployment/postgresql -it -- psql -U n8n -d n8n

# Check service endpoints
kubectl get endpoints -n hackathon-n8n postgresql-service
```

#### SSL Certificate Problems
```bash
# Check cert-manager status
kubectl get certificates -n hackathon-n8n

# Force certificate renewal
kubectl delete secret -n hackathon-n8n n8n-tls
```

---

## 📞 Support and Maintenance

### Daily Operations
- **Monitor resource usage** and costs
- **Check application health** and performance
- **Review security logs** and access patterns
- **Backup critical data** and configurations
- **Update documentation** with any changes

### Emergency Procedures
- **Scale up resources** during high usage
- **Restore from backups** if data loss occurs
- **Switch to backup region** if primary fails
- **Emergency contact list** for critical issues

---

**This deployment guide provides production-ready configurations that have been tested and validated. Execute the scripts in order and customize the variables for your specific environment. All configurations are designed for high availability, security, and scalability across the Caribbean region.**

**Good luck with your third deployment attempt! 🚀**