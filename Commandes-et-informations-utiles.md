# 🛠️ Commandes utiles

- Arrêter OpenMAINT :  
  ```powershell
  docker-compose down
  ```

- Supprimer aussi les données SQL (⚠️ irréversible) :  
  ```powershell
  docker-compose down -v
  ```

- Voir les logs en direct :  
  ```powershell
  docker-compose logs -f
  ```

---

# 💾 Persistance des données

- Les données PostgreSQL sont stockées dans un volume Docker (`db_data`).  
- Les scripts dans `sql/` sont exécutés uniquement **au premier lancement**.  

---