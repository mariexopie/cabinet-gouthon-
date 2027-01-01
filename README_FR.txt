CABINET GOUTHON — VERSION AUTONOME DE TRAVAIL

Contenu : site statique indépendant, contenus issus du ZIP original, images et logo, interface d’édition simple.

TEST LOCAL : ouvrir index.html dans un navigateur via un petit serveur web (pas directement en file://, car le site charge un fichier JSON).
PUBLICATION : déposer le dossier du site sur un hébergeur statique tel que Cloudflare Pages.

ADMINISTRATION : ouvrir /admin.html. Modifier les champs puis télécharger site-data.json. Remplacer content/site-data.json par ce fichier et redéployer le site.

LIMITES IMPORTANTES : cette première version ne fournit PAS encore un CMS avec sauvegarde en ligne ni une authentification sécurisée. L’interface d’administration est un outil local de préparation des contenus. Pour une édition en ligne depuis le téléphone, il faudra connecter un CMS et un stockage sécurisé (par exemple Decap CMS avec dépôt Git et authentification). Le formulaire de devis ouvre le logiciel de messagerie ; aucun envoi automatique serveur n’est configuré.

Palette reprise du projet original : bleu #0B168F, or #F3A20A, fond bleu très pâle. Les images d’illustration conservent leurs mentions d’origine.
