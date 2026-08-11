# Pipeline ETL & Déduplication sur Databricks (Spark SQL)

Ce projet présente la mise en place d'un pipeline ETL et de déduplication de données clients multi-sources (CRM & ERP) à l'échelle, développé sous **Databricks / Spark SQL**.

## 📌 Fonctionnalités & Architecture
- **Ingestion sous Unity Catalog (Volumes) :** Gestion explicite des délimiteurs et des encodages (`UTF-8` vs `ISO-8859-1`).
- **Transformations modulaires (CTE) :** Nettoyage des numéros de téléphone et codes postaux avec `REGEXP_REPLACE` et `LPAD`.
- **Parsing tolérant des dates :** Utilisation de `COALESCE` et `TRY_TO_DATE` pour prendre en charge simultanément les formats de dates ISO (`yyyy-MM-dd`) et français (`dd/MM/yyyy`).
- **Déduplication avancée :** Utilisation des fonctions de fenêtrage (`ROW_NUMBER() OVER (PARTITION BY mail ORDER BY date DESC)`) pour retenir l'état client le plus récent.

## 🛠️ Stack technique
- **Databricks**
- **Spark SQL / PySpark**
- **Unity Catalog**

## 📂 Contenu du dépôt
- `base_client_sql.ipynb` : Notebook Databricks contenant l'ensemble des transformations SQL et le pipeline d'exportation.