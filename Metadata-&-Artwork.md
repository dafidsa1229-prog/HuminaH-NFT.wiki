# 🖼️ Metadata & Artwork

- **Base URI:** `https://<your-metadata-host>/`
- JSON Metadata berisi:
  - `name` : Nama NFT
  - `description` : Deskripsi unik
  - `image` : Link ke IPFS atau server
  - `attributes` : Trait dan rarity

> Contoh JSON:
```json
{
  "name": "HuminaH #001",
  "description": "HuminaH NFT Collection",
  "image": "ipfs://Qm...",
  "attributes": [
    { "trait_type": "Background", "value": "Blue" },
    { "trait_type": "Eyes", "value": "Star" }
  ]
}
```
