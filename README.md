# TP 10 : Authentification JDBC / JPA avec Spring Security

##  Description du Projet
Ce TP vise à remplacer l'authentification en mémoire utilisée dans les TP précédents par une authentification persistante basée sur une base de données MySQL. Il implémente un système complet d'authentification sécurisée avec Spring Security, Spring Data JPA et BCrypt.

##  Objectifs Pédagogiques
-  Créer une base MySQL contenant des utilisateurs et des rôles
-  Configurer Spring Data JPA pour accéder aux données
-  Implémenter un UserDetailsService personnalisé
-  Sécuriser les mots de passe avec BCrypt
-  Comprendre le flux complet d'authentification persistante

##  Fonctionnalités

###  Sécurité
- **Authentification JPA** avec base de données MySQL
- **Gestion des rôles** (USER, ADMIN) avec autorisations
- **Encodage BCrypt** pour les mots de passe
- **Protection CSRF** intégrée
- **Sessions sécurisées** avec gestion des timeout

###  Gestion des Utilisateurs
- **Inscription automatique** des comptes de démonstration
- **Interface d'administration** complète
- **Gestion des rôles** et permissions
- **Tableau de bord** personnalisé par rôle

###  Interface Utilisateur
- **Design moderne** avec Bootstrap 5
- **Interface responsive** pour tous devices
- **Animations CSS** fluides
- **Palette de couleurs** professionnelle
- **Icônes Font Awesome**

##  Démarrage Rapide

### Prérequis
- **Java 17** ou supérieur
- **MySQL 8.0** ou supérieur
- **Maven 3.6** ou supérieur
- **IDE** (IntelliJ IDEA recommandé)

### Installation

1. **Cloner le projet**
   bash
   git clone https:////github.com/hbenziat1318-cloud/TP-10-Authentification-JDBC-JPA.git
   cd spring-security-jpa
   

2. **Configurer la base de données**
   sql
   CREATE DATABASE security_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   

3. **Configurer l'application**
   Éditez `src/main/resources/application.properties` :
   properties
   spring.datasource.url=jdbc:mysql://localhost:3306/security_db
   spring.datasource.username=votre_username
   spring.datasource.password=votre_password
   

4. **Lancer l'application**
   bash
   mvn spring-boot:run
   
   
   Ou via IntelliJ :
   - Ouvrez le projet
   - Lancez `SpringSecurityJpaApplication.java`

5. **Accéder à l'application**
   
   http://localhost:8080
   

##  Comptes de Test

| Utilisateur | Mot de passe | Rôles        | Accès                     |
|-------------|--------------|--------------|---------------------------|
| `admin`     | `1234`       | ROLE_ADMIN   | Toutes les fonctionnalités |
| `user`      | `1111`       | ROLE_USER    | Pages utilisateur         |

##  Structure du Projet

`````
spring-security-jpa/
├── src/main/java/ma/fstg/security/
│   ├── config/
│   │   ├── SecurityConfig.java          # Configuration Spring Security
│   │   └── DatabaseInitializer.java     # Initialisation des données
│   ├── controllers/
│   │   └── HomeController.java          # Contrôleurs MVC
│   ├── entities/
│   │   ├── User.java                    # Entité Utilisateur
│   │   └── Role.java                    # Entité Rôle
│   ├── repositories/
│   │   ├── UserRepository.java          # Repository JPA User
│   │   └── RoleRepository.java          # Repository JPA Role
│   └── services/
│       └── CustomUserDetailsService.java # Service d'authentification
├── src/main/resources/
│   ├── static/css/
│   │   └── custom.css                   # Styles personnalisés
│   ├── templates/
│   │   ├── admin/
│   │   │   └── manage.html              # Page d'administration
│   │   ├── user/
│   │   │   └── profile.html             # Profil utilisateur
│   │   ├── dashboard.html               # Tableau de bord
│   │   ├── login.html                   # Page de connexion
│   │   └── access-denied.html           # Page accès refusé
│   └── application.properties           # Configuration
└── pom.xml                              # Dépendances Maven


````
`````
##  Technologies Utilisées

### Backend
- **Spring Boot 3.2.0** - Framework principal
- **Spring Security 6.0** - Authentification & autorisation
- **Spring Data JPA** - Persistance des données
- **MySQL Driver** - Connecteur base de données
- **Lombok** - Réduction du code boilerplate

### Frontend
- **Thymeleaf** - Moteur de templates
- **Bootstrap 5.1.3** - Framework CSS
- **Font Awesome 6.0** - Icônes
- **JavaScript ES6** - Interactivité

### Outils de Développement
- **Spring Boot DevTools** - Rechargement à chaud
- **Maven** - Gestion des dépendances
- **Hibernate** - ORM

  ````
##  Configuration de Sécurité

### Règles d'Accès
java
.requestMatchers("/login", "/register").permitAll()
<br>
.requestMatchers("/admin/").hasRole("ADMIN")
<br>

.requestMatchers("/user/").hasAnyRole("USER", "ADMIN")
<br>

.anyRequest().authenticated()


### Fonctionnalités de Sécurité Implémentées
-  Authentification basée sur JPA
-  Hachage BCrypt des mots de passe
-  Gestion des sessions
-  Protection CSRF
-  Pages d'erreur personnalisées
-  Logout sécurisé

##  Base de Données

### Schéma Automatique
Les tables sont créées automatiquement par Hibernate :
- `users` - Table des utilisateurs
- `roles` - Table des rôles
- `users_roles` - Table de jointure
- 
### Entités Principales
````

java
@Entity
public class User {
    private String username;
    private String password; // BCrypt encoded
    private boolean active;
    private Set<Role> roles;
}

@Entity
public class Role {
    private String name; // ROLE_ADMIN, ROLE_USER
}

````
##  Personnalisation du Style

### Variables CSS
````

Le projet utilise des variables CSS modernes :
css
:root {
    --primary-color: #4361ee;
    --secondary-color: #3a0ca3;
    --gradient-primary: linear-gradient(135deg, #4361ee 0%, #3a0ca3 100%);
}

````

### Composants Stylisés
- Navigation avec dégradés
- Cartes avec ombres et animations
- Boutons avec effets de hover
- Alertes colorées
- Badges modernes

##  Déploiement

### Développement
````

bash
mvn spring-boot:run
````


### Production
````

bash
mvn clean package
java -jar target/spring-security-jpa-0.0.1-SNAPSHOT.jar
````


##  Tests

Lancer les tests unitaires :
bash
mvn test


##  API Endpoints

| Méthode | Endpoint | Description | Accès |
|---------|----------|-------------|--------|
| GET | `/` | Redirection dashboard | Authentifié |
| GET | `/login` | Page de connexion | Public |
| POST | `/login` | Traitement connexion | Public |
| POST | `/logout` | Déconnexion | Authentifié |
| GET | `/dashboard` | Tableau de bord | Authentifié |
| GET | `/admin/manage` | Administration | ADMIN |
| GET | `/user/profile` | Profil utilisateur | USER, ADMIN |


##  Dépannage

### Problèmes Courants

1. **Erreur de connexion MySQL**
   - Vérifier les credentials dans `application.properties`
   - S'assurer que MySQL est démarré

2. **Styles non chargés**
   - Vérifier que `custom.css` est dans `src/main/resources/static/css/`
   - Redémarrer l'application

3. **Accès refusé aux pages admin**
   - Se connecter avec le compte `admin/1234`
   - Vérifier les rôles en base de données

### Logs de Débogage
Activez les logs détaillés dans `application.properties` :
properties
logging.level.ma.fstg.security=DEBUG
logging.level.org.springframework.security=DEBUG

## Démonstration 


https://github.com/user-attachments/assets/c82ea1d3-d2c6-4f24-82c9-261753a174c7




https://github.com/user-attachments/assets/6b291c0a-d368-4629-ba96-963c654f6930



https://github.com/user-attachments/assets/8915f35a-1a69-4351-b94e-40bb881ccf85




https://github.com/user-attachments/assets/d5376170-85b2-4100-9145-e0348745cdd9



## Encadrement & Auteur
**Réalisée par**: BENZIAT hana
<br>
**Encadré par**: Mr.LACHGAR mohammed

