# Kubernetes(AWS ECS or EKS)기반 배포 자동화

## 목차

> - [클라우드 인프라 스트럭처](#클라우드-인프라-스트럭처)
> - [Kubernetes 아키텍처 다이어그램](#kubernetes-아키텍처-다이어그램)
> - [Kubernetes 리소스 명세서](#kubernetes-리소스-명세서)

## 클라우드 인프라 스트럭처

## Kubernetes 아키텍처 다이어그램 및 설명

### EKS 클러스터 다이어그램

![k8s diagram-k8s cluster diagram drawio](https://github.com/user-attachments/assets/072c1ffa-db5a-4f54-9731-e318e190d574)

### 클러스터 내 애플리케이션 배포 구조

#### dev-stage cluster

![6단계 dev+stage 클러스터 애플리케이션 다이어그램](https://github.com/user-attachments/assets/1db11121-e358-4e16-9d8d-a6e21cddc4c6)

개발 및 스테이징 클러스터는 프로덕션과 분리된 비프로덕션 환경으로, 새로운 기능이나 변경사항을 안전하게 시험하는
데 사용된다. 이 환경은 실제 프로덕션과 최대한 유사하게 Kubernetes로 구성하여, 개발 단계에서 발견되지 않은 문제
가 프로덕션에서 최소화되도록 했다. 개발(Dev)과 스테이징(Stage)을 하나의 EKS 클러스터 내 다른 네임스페이스
(Namespace)나 격리된 환경으로 운영하는 전략을 취했다. 이렇게 하면 인프라 비용을 절약하면서도 스테이징 단계에
서 프로덕션과 동일한 조건으로 애플리케이션을 배포해 볼 수 있다. 예를 들어, 
코드가 배포되고, 
dev 네임스페이스에는 개발 중인 최신
stage 네임스페이스에는 릴리즈 후보 버전이 배포되어 실제 운영과 유사한 트래픽 시뮬레이션 및
최종 검증을 수행한다.

개발/스테이징 클러스터를 별도로 둔 이유는 안전한 테스트와 검증을 위함이다. 프로덕션에 영향을 주지 않고도 새로운
Kubernetes 버전 업그레이드나 서비스 변경을 미리 연습하고 문제를 발견할 수 있다 . Onfido 사례에서도 프로덕
션 클러스터와 별도로 여러 프리프로덕션 클러스터에서 충분한 테스트를 거쳐 업그레이드 위험을 낮추었다 . 마찬가
지로, 우리 서비스도 개발/스테이징 환경에서 새로운 기능을 검증함으로써 프로덕션 배포 시 품질과 안정성을 확보한다.

또한 이 클러스터는 개발자들에게 다소 자유로운 실험 공간을 제공하여, 컨테이너 설정이나 ConfigMap 변경을 시도해보고
성능 모니터링을 통해 튜닝할 수 있게 한다. 이러한 격리된 비프로덕션 환경 덕분에 개발 주기가 빨라지고, 최종 사용자
에게 가치를 전달하기 전에 충분한 신뢰성을 가지게 된다.

#### prod cluster

![6단계 prod 클러스터 애플리케이션 다이어그램](https://github.com/user-attachments/assets/02579799-3b69-4815-9507-3bf872b75b50)

프로덕션 클러스터는 서비스 트래픽을 처리하는 운영 환경으로, AWS EKS를 통해 관리된다. 이 클러스터는 여러 가용
영역(AZ)에 걸쳐 워커 노드를 분산 배치하여 단일 장애 지점을 제거하고 안정성을 높인다. 예를 들어, 노드 그룹을 멀티
AZ로 구성함으로써 한 AZ에 문제가 발생해도 서비스가 지속되도록 했다. 클러스터 내에는 뉴스 요약 API, 타임라인 생
성기 등 주요 마이크로서비스들의 Deployment가 배포되며, 각 Deployment는 요청 부하에 따라 여러 개의 Pod 인
스턴스를 유지한다. 프로덕션 클러스터는 외부 사용자에게 서비스를 제공하기 위해 AWS 로드 밸런서(ALB)와 통합된
다. Kubernetes Service 리소스를 LoadBalancer 타입으로 설정하여 외부 트래픽을 해당 마이크로서비스의 Pod로
라우팅하며, 이를 통해 클라이언트는 안정적인 단일 엔드포인트로 서비스에 접근할 수 있다.

이러한 프로덕션 클러스터 구조를 채택한 이유는 신뢰성과 성능 보장이다. 멀티 AZ 배포는 24시간 뉴스 서비스에 필요
한 고가용성을 달성하게 해주며, EKS의 관리형 제어 플레인을 사용함으로써 Kubernetes 업그레이드나 제어부 이슈로
인한 서비스 중단 위험을 감소시켰다.

또한 프로덕션 클러스터를 별도로 운영함으로써, 개발/테스트 활동이 운영 서비스에 영향을 주지 않도록 격리하였다. 프
로덕션 환경에서는 오직 검증된 이미지와 설정만 배포되며, 이를 통해 예기치 않은 장애나 성능 저하 없이 안정적인 뉴
스 요약 API 제공이 가능하다.

### 변화한 CD 다이어그램

![6단계 CD 파이프라인](https://github.com/user-attachments/assets/7f43d9c9-6cc7-45bf-9780-7cc23333aa81)

이 CI/CD 파이프라인 설계는 배포 속도와 안정성을 동시에 확보하기 위한 것이다. 자동화된 컨테이너 빌드/배포로 개발
부터 출시까지 리드타임을 단축하여 요구사항 변화에 민첩하게 대응한다. 동시에 Canary 등의 기법으로 배포 위험을
제어하여, 문제가 발생하면 빠르게 롤백하거나 트래픽 비율을 조정해 영향 범위를 최소화할 수 있다. Kubernetes와
EKS 환경은 이러한 전략을 지원하기에 적합한데, 예를 들어 서비스 메쉬(AWS App Mesh 등)와 연계하면 트래픽의 일
부만 새 버전에 보낼 수 있고, Ingress 컨트롤러와 Istio 등을 활용하여 정교한 라우팅 정책을 적용할 수 있다. 이러한 설
계로 엔지니어팀은 배포에 대한 신뢰를 가지고 빈번한 업데이트를 수행할 수 있으며, 서비스 품질을 지속적으로 향상시
킬 수 있다.

### 모니터링 + 오토 스케일링 다이어그램

![6단계 모니터링 다이어그램 v2](https://github.com/user-attachments/assets/6fd45d2a-fcc9-4828-bf18-d5e78c9b7244)

뉴스 타임라인 서비스는 시간대나 이슈 발생 상황에 따라 트래픽 급증이 있을 수 있다. 이를 대비해 Kubernetes의
HPA(Horizontal Pod Autoscaler)를 활용하여 애플리케이션 Pod의 수를 자동으로 조정한다. 각 마이크로서비스
Deployment에는 HPA 설정을 붙여, CPU 사용률 또는 커스텀 지표(QPS 등)가 사전에 정한 임계치를 넘으면 추가
Pod를 생성하고, 낮아지면 축소한다. 예를 들어 요약 API의 경우 평균 CPU 사용률 70%를 넘길 경우 최대 10개까지
Pod를 늘리도록 설정할 수 있다. HPA를 통해 수평 확장이 자동화되어, 예기치 않은 트래픽 폭주 시에도 서비스 응답성
을 유지한다. 또한 클러스터 오토스케일러를 EKS에 구성하여, Pod 증가로 노드 자원이 부족할 경우 자동으로 EC2 워커
노드 수를 증가시킨다. 이는 AWS Auto Scaling 그룹과 연동되어 동작하며, 사용되지 않는 리소스는 자동으로 축소해
비용 효율성도 높인다.  

모니터링 부분에서는 프로메테우스(Prometheus)와 그래파나(Grafana) 등의 오픈 소스 스택과 AWS CloudWatch
를 조합하여 활용한다. 클러스터 내부에 Prometheus를 배포하여 애플리케이션 메트릭(예: 요청 지연, 에러율)과
Kubernetes 시스템 메트릭을 수집하고, Grafana 대시보드로 시각화한다. 또한 EKS의 컨테이너 인사이트(Container
 Insights)나 CloudWatch 에이전트를 통해 노드 및 인프라 수준의 지표(CPU, 메모리, 네트워크)를 모니터링하고 경보
(Alarm)를 설정한다.
 
이러한 모니터링 체계는 HPA의 동작에도 활용되는데, Prometheus Adapter를 통해 애플리케이션 지표를 HPA의 스
케일 트리거로 사용할 수 있다. 예를 들어 실시간 뉴스 기사 수집량을 측정하여 이를 기준으로 자동 확장하는 것도 가능
하다. 종합적인 모니터링과 로그 수집(예: EFK 스택 – Elasticsearch/Fluentd/Kibana 혹은 CloudWatch Logs)을 통
해 서비스 가시성을 높였다. 운영팀은 대시보드와 알람을 통해 이상 징후를 조기에 발견하고 대응할 수 있으며, 카나리
배포 시에도 새로운 버전의 메트릭 변화를 면밀히 추적하여 안전성을 확인한다. 이처럼 오토스케일링과 모니터링을 긴
밀히 통합한 설계는 서비스의 성능 최적화와 안정적 운영을 뒷받침한다.

## 설계 및 타당성 보고서

### EKS 도입 이유 및 기대 효과

이전까지 서비스는 kubeadm으로 구축한 자체 Kubernetes 클러스터 또는 전통적인 VM 환경에서 운영되고 있었다고
가정한다. 해당 환경에서는 수동 관리의 한계와 기능적 부족함이 존재했다. 새로운 EKS 기반 Kubernetes로 전환한 주
요 이유와 기대 효과는 다음과 같다:

- 자동 확장 및 자원 효율성: 기존 환경에서는 트래픽 변화에 따라 수동으로 서버를 증설하거나, 고정된 용량을 유
지해야 했다. Kubernetes의 HPA와 클러스터 오토스케일러를 도입함으로써 사용량에 따른 자동 확장이 가능
해져, 평시에는 자원을 아끼고 피크 시에는 신속히 확장하여 서비스 중단 없이 요구를 처리한다. 이는 뉴스 서비
스처럼 트래픽 변동이 심한 업무에 필수적이다 .

- 무중단 배포 및 Canary 기능: kubeadm 수준의 기본 환경에서는 애플리케이션 배포 시 수동으로 순차 업데이
트하거나 별도 스크립트에 의존해야 했고, Canary와 같은 정교한 배포 전략 구현이 어려웠다. Kubernetes의
Deployment 리소스는 롤링 업데이트로 무중단 배포를 지원하고, 앞서 설명한 카나리 배포도 서비스 메쉬나
Ingress 설정을 통해 구현할 수 있다. 이를 통해 새로운 기능을 부분적으로 릴리스하고 검증하는 DevOps 문화
를 실현하여, 배포로 인한 위험을 줄이면서도 배포 빈도를 높일 수 있다.

- 구성 관리 강화(ConfigMap/Secret): 이전에는 환경별 설정을 애플리케이션 패키지에 포함하거나 수동으로
변경해야 했을 수 있다. Kubernetes의 ConfigMap과 Secret 리소스를 이용하면, 코드를 수정하지 않고도 설
정 값을 외부화하여 관리할 수 있다. 예를 들어 API 키나 DB 연결 정보 등을 Secret으로 안전하게 저장하고, 요
약 길이나 캐시 TTL 등의 설정은 ConfigMap으로 분리하여 환경(Dev/Stage/Prod)마다 다르게 적용할 수 있
다. 이로써 설정 변경이 필요할 때 애플리케이션 재배포 없이 ConfigMap만 교체하거나 롤링 업데이트하여 유
연성을 확보한다.

- 운영 편의성과 안정성(EKS의 장점): Amazon EKS를 사용하면 Kubernetes 제어 플레인 관리(마스터 노드 관
리, etcd 백업 등)를 AWS가 담당하므로, 운영팀은 클러스터 업그레이드나 패치 적용에 드는 시간을 절약한다
EKS는 고가용성으로 설계된 관리형 컨트롤 플레인을 제공하고, AWS IAM과 연동된 보안 설정(IAM
Roles for Service Accounts 등)으로 보안 측면도 향상된다. 또한 CloudWatch, ALB Ingress Controller,
ECR 등 AWS 서비스와의 원활한 통합으로 모니터링, 로깅, 배포가 수월해졌다. 결과적으로 Kubernetes로의
전환은 서비스의 확장성, 민첩성, 안정성을 크게 향상시켰고, EKS 도입을 통해 운영 부담을 줄여 개발 생산성을
높이는 효과를 얻었다

## Kubernetes 리소스 명세서

본 문서는 Dev, Stage, Prod 환경을 위한 Kubernetes 리소스를 정의하고 각 구성 요소에 대한 간단한 설명을 포함합니다. CD 설계 문서를 기반으로 하며, EKS 환경에서의 실 배포를 가정합니다.

---

## 디렉토리 구조

```bash
k8s/
├── dev/
│   ├── namespace.yaml         # 개발 네임스페이스 정의
│   ├── deployment.yaml        # dev용 앱 배포 리소스
│   ├── service.yaml           # ClusterIP 서비스
│   └── ingress.yaml           # dev 도메인용 Ingress 정의
├── stage/
│   ├── namespace.yaml         # 스테이징 네임스페이스 정의
│   ├── deployment.yaml        # stage용 앱 배포 리소스
│   ├── service.yaml           # ClusterIP 서비스
│   └── ingress.yaml           # stage 도메인용 Ingress 정의
└── prod/
    ├── namespace.yaml         # 운영 네임스페이스 정의
    ├── deployment.yaml        # 운영 환경 배포 설정 (replica 증가)
    ├── service.yaml           # 외부 노출을 위한 LoadBalancer 서비스
    ├── ingress.yaml           # 실제 서비스 도메인 대응 Ingress
    ├── hpa.yaml               # HPA 설정 (CPU 기준)
    └── monitoring.yaml        # Prometheus 모니터링 설정
```

---

## dev 환경 리소스

### `dev/namespace.yaml`

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
```

> 개발용 네임스페이스로 리소스 격리를 위함.

### `dev/deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  namespace: dev
spec:
  replicas: 2
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
        - name: my-app-container
          image: my-app:latest
          ports:
            - containerPort: 80
```

> dev 환경은 테스트 용도이므로 replica 수는 최소화.

### `dev/service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-service
  namespace: dev
spec:
  selector:
    app: my-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: ClusterIP
```

> 내부 통신용 서비스 정의.

### `dev/ingress.yaml`

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app-ingress
  namespace: dev
  annotations:
    kubernetes.io/ingress.class: nginx
spec:
  rules:
    - host: dev.myapp.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: my-app-service
                port:
                  number: 80
```

> 개발 환경에서 사용할 도메인 기반 라우팅.

---

## stage 환경 리소스

(stage는 dev와 거의 동일하되 네임스페이스, 도메인만 변경)

### `stage/namespace.yaml`, `deployment.yaml`, `service.yaml`, `ingress.yaml`

* 네임스페이스: `stage`
* 도메인: `stage.myapp.example.com`
* replica 수: 2 (pre-prod 검증 수준)

---

## prod 환경 리소스

### `prod/namespace.yaml`

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: prod
```

> 운영 리소스를 위한 별도 네임스페이스.

### `prod/deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  namespace: prod
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
        - name: my-app-container
          image: my-app:latest
          ports:
            - containerPort: 80
```

> 운영 환경에 맞게 replica 수 증가 (3개 이상).

### `prod/service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-service
  namespace: prod
spec:
  selector:
    app: my-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: LoadBalancer
```

> 외부 노출을 위한 서비스, AWS LB 연결 목적.

### `prod/ingress.yaml`

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app-ingress
  namespace: prod
  annotations:
    kubernetes.io/ingress.class: nginx
spec:
  rules:
    - host: myapp.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: my-app-service
                port:
                  number: 80
```

> 사용자 접근을 위한 실 서비스 도메인 Ingress.

### `prod/hpa.yaml`

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
  namespace: prod
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 3
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
```

> CPU 사용률 기준 자동 스케일링 설정.

### `prod/monitoring.yaml`

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: my-app-monitor
  namespace: prod
  labels:
    release: prometheus
spec:
  selector:
    matchLabels:
      app: my-app
  endpoints:
    - port: http
      interval: 30s
  namespaceSelector:
    matchNames:
      - prod
```

> Prometheus Operator 기반 모니터링 연동.

---

해당 리소스들은 CD 파이프라인에서 각 환경으로 자동 배포될 수 있도록 GitOps 구조 (예: ArgoCD)와의 연동을 고려해 관리됩니다.
