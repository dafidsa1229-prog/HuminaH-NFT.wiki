# 🛠️ Smart Contract: HuminaH.sol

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
