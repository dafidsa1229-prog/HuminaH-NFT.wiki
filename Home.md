# 🌟 HuminaH NFT Collection

![HuminaH Logo](https://your-logo-link.com/logo.png)

**Creator:** Dafid Saeful Arifin  
**Repository:** [dafidsa1229-prog/HuminaH](https://github.com/dafidsa1229-prog/HuminaH)  
**Smart Contract:** `HuminaH.sol`  
**Blockchain:** Ethereum / Polygon

---

## 🖼️ About

HuminaH NFT adalah koleksi NFT unik berbasis **ERC721** dengan fokus pada keamanan, transparansi, dan pengalaman pengguna yang elegan.  
Koleksi ini menampilkan karya digital eksklusif dengan **supply terbatas 1000 NFT**.

| Feature | Detail |
|---------|--------|
| Max Supply | 1000 NFT |
| Mint Price | 0.01 ETH |
| Max Per Wallet | 20 NFT |
| Contract Standard | ERC721Enumerable |
| Security | OpenZeppelin + Defender |

---

## 🔗 Quick Links

- [Smart Contract](./Smart-Contract)  
- [Security](./Security)  
- [Metadata & Artwork](./Metadata)  
- [Deployment & Minting](./Deployment)  
- [Defender Issue Template](https://github.com/dafidsa1229-prog/HuminaH/blob/main/.github/ISSUE_TEMPLATE/DEFENDER_ISSUE_TEMPLATE.md)

## # 🛠️ Smart Contract: HuminaH.sol

**Symbol:** HMH  
**Contract Type:** ERC721Enumerable, Ownable, ReentrancyGuard

### 🔹 Fungsi Utama

| Function | Description | Access |
|----------|------------|--------|
| mintNFT(uint256 _mintAmount) | Mint publik hingga 10 NFT per transaksi | Public |
| ownerMint(address to, uint256 _mintAmount) | Mint oleh pemilik | OnlyOwner |
| setMintingActive(bool _state) | Aktif/nonaktifkan mint publik | OnlyOwner |
| setMintPrice(uint256 _newPrice) | Ubah harga mint | OnlyOwner |
| setBaseURI(string _newBaseURI) | Ubah metadata base URI | OnlyOwner |
| withdraw() | Tarik hasil minting | OnlyOwner |

> Semua fungsi dilengkapi event logging dan keamanan reentrancy.
### # 🔐 Security

HuminaH NFT mengutamakan keamanan kontrak dengan:

- OpenZeppelin Contracts (ERC721Enumerable, Ownable, ReentrancyGuard)  
- OpenZeppelin Defender untuk monitoring & autoremidi  
- Defender Issue Template siap digunakan: [.github/ISSUE_TEMPLATE/DEFENDER_ISSUE_TEMPLATE.md](https://github.com/dafidsa1229-prog/HuminaH/blob/main/.github/ISSUE_TEMPLATE/DEFENDER_ISSUE_TEMPLATE.md)  

### 🔹 Best Practices
- Audit internal sebelum mainnet  
- Batasi mint per wallet  
- Emit event setiap aksi penting
#### # 🖼️ Metadata & Artwork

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
##### # 🚀 Deployment & Minting

1. Deploy contract via **Remix** atau **Hardhat**  
2. Pastikan testnet minting berjalan lancar  
3. Mint publik dengan `mintNFT()`  
4. Owner mint dengan `ownerMint()`  
5. Tarik hasil minting menggunakan `withdraw()`  

### 🔹 Tips:
- Gunakan testnet Goerli/Sepolia sebelum mainnet  
- Cek `tokenURI` setiap NFT untuk memastikan metadata tampil  
- Gunakan Defender untuk monitoring transaksi

