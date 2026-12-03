# Au Bon Marché

Application console Python de gestion d’un marché de fruits et légumes. Projet réalisé en collaboration avec Rafael Da Silva A.

## Fonctionnalités

- Sélectionner ou créer un client, puis lui associer un panier.
- Acheter des produits à l’unité ou au kilo et suivre le stock restant.
- Afficher le stock et le récapitulatif des ventes du jour.

Le stock, les clients et les ventes sont conservés en mémoire pendant la session. Le projet n’utilise ni base de données ni paiement externe.

## Démarrage

Depuis la racine, avec Python 3.10 ou supérieur :

```bash
python main.py
```

Aucun paquet externe n’est nécessaire. Dans le menu, choisissez d’abord un client, puis ouvrez le panier pour effectuer une vente.

## Structure du projet

| Fichier | Rôle |
| --- | --- |
| `main.py` | Menu, catalogue initial et parcours d’achat |
| `product_classe.py` et `inventory_manager.py` | Produits et stock |
| `client.py` et `shopping_cart.py` | Client et panier |
| `history_record.py` | Historique des achats |
