# bistoufly34.github.io

Sert la clé **publique** de l'application Tesla Fleet de Home Assistant, à l'adresse
`https://bistoufly34.github.io/.well-known/appspecific/com.tesla.3p.public-key.pem`
(origine déclarée dans l'application sur developer.tesla.com).

- `.nojekyll` : sans lui, GitHub Pages ne publie pas le dossier `.well-known`.
- La clé privée reste dans Home Assistant (`tesla_fleet.key`) : jamais ici.
- Doc : https://www.home-assistant.io/integrations/tesla_fleet
