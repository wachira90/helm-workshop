# helm instruction

## Create namespace

kubectl create ns openai

## Create Chart

helm create openai

## structure file 

```
.
├── openai
│   ├── charts
│   ├── Chart.yaml
│   ├── templates
│   │   ├── deployment.yaml
│   │   ├── _helpers.tpl
│   │   ├── hpa.yaml
│   │   ├── httproute.yaml
│   │   ├── ingress.yaml
│   │   ├── NOTES.txt
│   │   ├── serviceaccount.yaml
│   │   ├── service.yaml
│   │   └── tests
│   └── values.yaml
└── values.yml   <==  Create 

5 directories, 11 files
```

## Create File

"values.yml"

## create template verbose 

helm template web openai -f values.yml

## install chart 

helm install web openai -n openai -f values.yml

## list chart in namespace 

helm ls -n openai

## uninstall

helm uninstall web -n openai

## add environment

values.yml

```yml
env:
  TZ: "Asia/Bangkok"
```

openai/templates/deployment.yaml

```yml
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          env:
            {{- range $key, $value := .Values.env }}
            - name: {{ $key }}
              value: {{ $value | quote }}
            {{- end }}
```

## add secret

values.yml

```yml
secrets:
  dbPassword: "admin"
  dbredisauth: "my-redis-auth"
```

openai/templates/deployment.yaml

```yml
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: {{ include "meet.fullname" . }}-secret
                  key: db-password
            - name: DB_REDISAUTH
              valueFrom:
                secretKeyRef:
                  name: {{ include "meet.fullname" . }}-secret
                  key: db-redisauth
          imagePullPolicy: {{ .Values.image.pullPolicy }}
```