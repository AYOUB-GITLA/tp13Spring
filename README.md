# TP OAuth2 / OpenID Connect — oauth2-client

## Structure du projet

```
oauth2-client/
├── pom.xml
├── README.md
└── src/
    └── main/
        ├── java/ma/ens/security/
        │   ├── Oauth2ClientApplication.java
        │   ├── web/
        │   │   └── HomeController.java
        │   └── config/
        │       └── SecurityConfig.java
        └── resources/
            ├── application.yml
            └── templates/
                ├── index.html
                └── profile.html
```

---

##  MODIFICATION OBLIGATOIRE AVANT DE LANCER

### Configurer vos identifiants Google OAuth2

Dans `src/main/resources/application.yml`, remplacez les valeurs factices par
vos vraies clés obtenues depuis la Google Cloud Console :

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          google:
            client-id: J AI ID GENERER PAR GOOGLE ICI
            client-secret: ET LE CODE SECRET GENERER ICI 
```

---

## Comment obtenir les identifiants Google (Étape 2 du TP)

1. Aller sur https://console.cloud.google.com
2. Créer un nouveau projet (ou en sélectionner un existant)
3. Menu : **APIs & Services → Identifiants → Créer des identifiants → ID client OAuth 2.0**
4. Type d'application : **Application Web**
5. Dans **URI de redirection autorisés**, ajouter :
   ```
   http://localhost:9090/login/oauth2/code/google
   ```
6. Copier le **Client ID** et le **Client Secret** générés
7. Les coller dans `application.yml`

---

## Variante Keycloak (Étape 6 du TP)

Si on veux utiliser Keycloak à la place de Google, remplacez le bloc
`registration` et `provider` dans `application.yml` par :

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          keycloak:
            client-id: spring-oauth-client
            client-secret: 5fae9b43-xxxx
            authorization-grant-type: authorization_code
            redirect-uri: "{baseUrl}/login/oauth2/code/keycloak"
            scope:
              - openid
              - profile
              - email
        provider:
          keycloak:
            issuer-uri: http://localhost:8080/realms/ens-realm
```

Et dans `index.html`, remplacez le lien de connexion par :
```html
<a href="/oauth2/authorization/keycloak" class="btn">
     Se connecter avec Keycloak
</a>
```

---

## Prérequis

- Java 17+
- Maven 3.6+
- Connexion internet (pour l'authentification Google)
- IntelliJ IDEA (recommandé)

---

## Lancer le projet dans IntelliJ IDEA

1. **Ouvrir** le projet : `File > Open` → sélectionner le dossier `oauth2-client`
2. **Laisser Maven** télécharger les dépendances
3.  `application.yml` contient mes identifiants Google
4. Ouvrir le navigateur : http://localhost:9090

---

## Lancer avec Maven en ligne de commande

```bash
mvn spring-boot:run
```

---

## Flux de fonctionnement

```
Utilisateur → http://localhost:9090/profile
           → Redirigé vers accounts.google.com
           → Authentification Google
           → Retour vers http://localhost:8080/login/oauth2/code/google
           → Spring échange le code contre Access Token + ID Token
           → Affichage de /profile avec nom, email et photo
```

---

## Fichiers ajoutés par rapport au TP (non fournis dans le document)

- `Oauth2ClientApplication.java` — classe principale Spring Boot (indispensable)
- `index.html` — page d'accueil avec bouton de connexion Google (non fournie dans le TP)
- Le `profile.html` du TP contenait des balises `<p>` incomplètes (le contenu
  Thymeleaf était absent du PDF). Les expressions `th:text="${name}"` et
  `th:text="${email}"` ont été ajoutées pour afficher correctement les données.
- `thymeleaf-extras-springsecurity6` ajouté dans `pom.xml` pour les balises
  `sec:authorize` dans les templates (nécessaire avec Spring Boot 3.x).

EXECUTABLE 

PAGE D'ACCUEIL COMMUNE ENTRE UTILISATEUR INTERN ET EXTERN 
![img_1.png](img_1.png)

UTILISATEUR EXTERNE : BLOQUE
![img.png](img.png)

UTILISATEUR INTERNE : ACCEPTE
![img_2.png](img_2.png)

![img_3.png](img_3.png)

PAGE PRIFIL DE L UTILISATEUR : 
![img_4.png](img_4.png)


