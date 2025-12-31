# TP 33 – Déploiement d’une application Spring Boot sur Kubernetes
# Par: Rim EL ABBASSI

---

## 🎯 Objectifs pédagogiques

- Développer une API REST avec **Spring Boot**
- Conteneuriser une application avec **Docker**
- Créer des manifests Kubernetes (**Deployment**, **Service**)
- Déployer une application sur **Minikube**
- Exposer une API via un **Service NodePort**
- Observer et diagnostiquer les ressources Kubernetes
- Externaliser la configuration avec une **ConfigMap** (optionnel)

---

## 🧩 Scénario

Une API REST Spring Boot expose l’endpoint :
GET /api/hello


Elle retourne un message JSON.  
L’objectif est de déployer cette API sur Kubernetes et de l’exposer à l’extérieur du cluster.

---

<img width="1001" height="304" alt="image" src="https://github.com/user-attachments/assets/1b2d66b1-b253-4f18-a56b-9969440c78b0" />
