## Requirements
- Host with Docker and Docker Compose
- About 7GB of RAM for all three services
- SSD with at least 150GB free
- A Monero primary wallet address


## Layout
```
.
├── compose.yaml
├── .env                # WALLET=4...
├── xmrig/
│   └── Dockerfile      # builds the XMRig image
└── data/
    ├── monero/         # blockchain (created on first start)
    └── p2pool/         # P2Pool cache and peer list
```

## Setup
### 1. Set your wallet
```bash
echo "WALLET=<YOUR_PRIMARY_ADDRESS>" > .env
```

### 2. Create data folders
```bash
mkdir -p data/monero data/p2pool
sudo chown -R <uid>:<gid> data/monero
sudo chown -R <uid>:<gid> data/p2pool  
```

### 3. Huges Pages
```bash
echo "vm.nr_hugepages=1280" | sudo tee /etc/sysctl.d/99-hugepages.conf
grep HugePages_ /proc/meminfo      # verify
```

## Start
### 1. Sync the blockchain first

The first sync takes about 8 hours (depending on CPU and SSD)
```bash
docker compose up -d monerod
docker compose logs -f monerod
```

### 2. Start everything
```bash
docker compose build xmrig
docker compose up -d
```

### 3. Check P2Pool
```bash
docker attach p2pool
```

Type `status`, Detach with `Ctrl+P` + `Ctrl+Q`. Wait until `Sidechain not loaded` is gone. 