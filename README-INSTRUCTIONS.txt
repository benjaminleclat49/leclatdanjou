OPTIMISATION MOBILE COMPLÉMENTAIRE — L’ÉCLAT D’ANJOU

Ce paquet contient uniquement la page d’accueil modifiée et les ressources utilisées par elle.

À publier à la racine du dépôt GitHub Pages :
- index.html (ajout du preload prioritaire de l’image hero pour mobile/ordinateur ; logo et portrait plus légers ; galeries locales compactes)
- logo-eclat-anjou.webp (nouveau logo redimensionné, transparence conservée)
- benjamin-eclat-anjou-compact.webp (portrait redimensionné)
- image4-compact.webp, image5-compact.webp, image6-compact.webp, image7-compact.webp (images de galerie redimensionnées)
- hero-noel-mobile.webp (version mobile compressée, même nom)
- cta-nouvelle.webp (bannière compressée, même nom)

IMPORTANT : conserver les autres fichiers du dépôt. Remplacer les fichiers portant le même nom et ajouter les nouveaux fichiers au même niveau que index.html. Le thème et les textes ne sont pas modifiés volontairement.

Limite : l’alerte de cache TTL (10 minutes) vient des en-têtes HTTP servis par GitHub Pages. Le fichier .htaccess ne permet pas de régler ces en-têtes sur GitHub Pages ; ce point ne se corrige pas en modifiant seulement le HTML. Le preload aide la découverte du LCP mais ne garantit pas à lui seul un score donné.

Après publication, lancer PageSpeed Insights en mobile puis bureau. Les scores et économies estimées peuvent varier.
