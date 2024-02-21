# Certificats utilisateur pour authentification wifi

## Group et utilisateur

Créer un nouveau group de sécurité

Ajouter un nouvel utilisateur et le rendre membre du groupe créée précédemment 

## Certificat Template 

Sur le serveur PKI, dupliquer le certificat template "user"

Appliquer les même options que ceux vu dans le labo deux pour le template computer

## GPO de distribution

Ne marche pas actuellement

## Règle NPS

Créer une nouvelle règle NPS via l'ajout rapide

Appliquer les modifications suivantes



## GPO de sécurité wifi

Modifier la GPO pour la sécurité 802.11

Appliquer user ou computer



## Conclusion

Maintenant que notre user possède un certificat, il est capable de se connecter au wifi 

Les traces de l'authentification se trouve sous l'évent viewer sur le serveur pki