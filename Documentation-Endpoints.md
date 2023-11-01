ceci est une brève explication pour chacun des points de terminaison d'authentification.

# Route public

### POST api/auth/registre:
Permet aux nouveaux utilisateurs de s'inscrire sur l'application, en fournissant les détails nécessaires tels que le nom, l'adresse e-mail et rôle et téléphone le mot de passe. La vérification de l'e-mail est requise lors de l'inscription pour garantir la propriété de l'e-mail fourni.

### POST api/auth/login:
Permet aux utilisateurs de se connecter à leurs comptes en fournissant un e-mail et un mot de passe valides. Une fois la connexion réussie, l'application génère un token Web JSON (JWT) pour l'authentification.

### POST api/auth/forgetpassword:
Permet aux utilisateurs de demander une réinitialisation de mot de passe en fournissant leur adresse e-mail enregistrée. Un e-mail de réinitialisation est envoyé à l'adresse e-mail fournie avec des instructions pour réinitialiser le mot de passe.

### POST api/auth/restPassword:
Permet aux utilisateurs de réinitialiser leur mot de passe à l'aide d'un jeton reçu dans l'e-mail de réinitialisation. Les utilisateurs fournissent leur nouveau mot de passe et l'application le met à jour si le token est valide, leur permettant ainsi de retrouver l'accès à leur compte.

### GET api/auth/activationEmail:
Permet aux utilisateurs d'activer leur compte en cliquant sur un lien dans un e-mail. L'e-mail est envoyé à l'adresse e-mail fournie lors de l'inscription. Le lien d'activation expire après un certain temps, généralement 24 ou 48 heures.

### POST api/auth/logout:
Permet aux utilisateurs de se déconnecter de leur compte.


# Route privée

Une route privée est une route d'API qui ne peut être accédée que par les utilisateurs authentifiés. Pour définir une route privée, vous devez utiliser un middleware d'authentification.

### POST api/user/Client
Permet aux utilisateurs de rôle client

### POST api/user/Livreur
Permet aux utilisateurs de rôle Livreur

### POST api/user/Manager
Permet aux utilisateurs de rôle Manager