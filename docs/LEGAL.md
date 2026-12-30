# Obligations pour un lancement en Europe

Liste de travail technique. Elle ne remplace pas un avis juridique : les textes légaux et
les points marqués « à valider » doivent être revus par un juriste avant la mise en ligne.

## Données personnelles (RGPD)

### Déjà en place

| Obligation | Réalisation |
| --- | --- |
| Consentement à l'inscription | Champs de consentement sur le compte (`users`) |
| Accès à ses données | `GET /api/auth/me/export/` |
| Suppression du compte | `POST /api/auth/delete-account/` |
| Sécurité | Mots de passe en Argon2, numéros de téléphone chiffrés, HTTPS |
| Durée de conservation | Notifications de plus de 90 jours supprimées chaque nuit |
| Politique de confidentialité | Page `/confidentialite/` et écran dans l'application |
| Permissions du téléphone | Contacts, appareil photo et photos demandés seulement à l'usage |

### À faire

| Point | Détail |
| --- | --- |
| Hébergement | Serveur et sauvegardes dans l'Union européenne |
| Sous-traitants | Liste et contrat pour chacun : Stripe, Twilio, Cloudinary, fournisseur d'emails, fournisseurs d'IA, Expo, hébergeur |
| Transferts hors UE | Plusieurs fournisseurs d'IA sont hors UE : clauses contractuelles, ou fournisseur européen |
| Journal d'entraînement de l'IA | `MINISITE_DATASET_ENABLED` vaut `True` par défaut dans le code. À passer à `False`, ou à soumettre à un consentement explicite. |
| Contacts du téléphone | Les invités n'ont pas consenti : préciser l'usage dans la politique, ne rien garder après l'envoi |
| Registre des traitements | À rédiger |
| Durées de conservation | À fixer pour les comptes inactifs, les invitations, les messages, les journaux |
| Violation de données | Procédure de notification à la CNIL sous 72 heures |
| Politique de confidentialité | À relire : elle doit citer les sous-traitants et les transferts réels |
| Mineurs | Âge minimum à fixer et à contrôler à l'inscription |

## Vente et abonnements

| Point | Détail |
| --- | --- |
| Conditions générales | Texte à relire par un juriste (écran existant dans l'application) |
| Mentions légales | Éditeur, hébergeur, contact : à ajouter à l'application et aux pages web |
| TVA sur les abonnements | Au taux du pays du client. À activer dans Stripe (calcul automatique de la taxe). |
| Factures | Émises par Stripe pour les abonnements. À vérifier : mentions obligatoires. |
| Droit de rétractation | 14 jours sur un abonnement souscrit en ligne. Information et parcours à prévoir. |
| Résiliation | Doit être aussi simple que la souscription. Le portail Stripe le permet. |
| Affichage des prix | Toutes taxes comprises pour un particulier |
| Billets | L'organisateur est le vendeur, Easevent l'intermédiaire. À écrire dans les conditions. |
| Remboursement des billets | Règle à fixer et à afficher avant l'achat |
| Statut de la plateforme | À valider : obligations d'un intermédiaire de paiement, couvertes par Stripe Connect |

## Contenus publiés par les utilisateurs

Messages, photos de souvenirs, commentaires et pages d'événements sont publiés par les
utilisateurs. Le règlement européen sur les services numériques et les règles des stores
imposent :

| Point | État |
| --- | --- |
| Signaler un contenu ou un utilisateur | À créer |
| Bloquer un utilisateur | À créer |
| Traiter les signalements côté administration | À créer |
| Point de contact pour les autorités et les utilisateurs | À ajouter |
| Règles de modération dans les conditions | À rédiger |

## Stores

| Point | Détail |
| --- | --- |
| Fiche de confidentialité Apple | Déclarer chaque donnée collectée |
| Formulaire de sécurité des données Google Play | Idem |
| Connexion avec Apple | Obligatoire sur iOS si une connexion Google est proposée |
| Suppression du compte | Accessible depuis l'application et par une adresse web (exigence Google Play) |
| Achats dans l'application | À valider : un abonnement à un service numérique vendu dans une application iOS relève en principe de l'achat intégré d'Apple |

## Autres

| Point | Détail |
| --- | --- |
| Cookies | La version web garde les jetons de session dans le navigateur. Pas de bandeau nécessaire sans mesure d'audience ni publicité. |
| Accessibilité | À valider : la directive européenne sur l'accessibilité vise le commerce en ligne, avec une exemption pour les très petites entreprises |
| Emails et SMS | Lien de désinscription dans les messages non transactionnels |
