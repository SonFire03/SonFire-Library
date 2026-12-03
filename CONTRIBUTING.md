# Contribuer à SonFire Library

La bibliothèque rassemble les fiches des projets SonFire. Le code, les APK et les versions restent dans leurs dépôts respectifs.

- **Lien cassé ou fiche inexacte ?** Ouvrez une issue dans Library.
- **Petite correction ?** Proposez directement une pull request.
- **Bug dans une application ?** Utilisez son propre dépôt.
- **Problème de sécurité ?** Passez par le [signalement privé](SECURITY.md), jamais par une issue publique.

Pour modifier une fiche, mettez à jour le README et, si nécessaire, `catalogue.json` dans la même PR. Vérifiez que les liens publics s’ouvrent sans connexion. N’ajoutez pas de lien privé, d’APK ni de capture contenant des informations personnelles.

Avant d’envoyer votre PR, vous pouvez vérifier la syntaxe du catalogue :

```sh
python3 -m json.tool catalogue.json >/dev/null
git diff --check
```

Les contributions à la bibliothèque sont proposées sous [licence MIT](LICENSE). Consultez aussi le [code de conduite](CODE_OF_CONDUCT.md).
