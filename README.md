# Homelab

Stack doméstica em um Orange Pi Zero (512 MB), com Armbian Debian 13 e Docker. Todos os serviços ficam no `docker-compose.yml` da raiz.

| Serviço | Função | Dados |
|---|---|---|
| `isponsorblocktv` | Silencia e pula anúncios do YouTube na TV | `/dados/isponsorblocktv/` |
| `pihole` | Bloqueia anúncios e rastreadores por DNS | `/dados/pihole/` |
| `beszel` e `beszel-agent` | Monitoram a placa e os contêineres | `/dados/beszel/` |

## Primeira instalação

A porta 53 do host precisa estar livre (`DNSStubListener=no` no `systemd-resolved`).

```bash
cd ~/homelab
cp .env.example .env && chmod 600 .env
nano .env
sudo docker compose run --rm isponsorblocktv --setup-cli
sudo docker compose up -d
```

Painel do Pi-hole: `http://IP_DA_PLACA/admin`

### Beszel

O agente precisa da chave pública que o hub gera na primeira subida:

```bash
sudo ssh-keygen -y -f /dados/beszel/hub/id_ed25519
nano .env   # cole a chave em BESZEL_KEY, entre aspas
sudo docker compose up -d beszel-agent
```

No painel, em `http://IP_DA_PLACA:8090`, adicione um sistema com o host `/beszel_socket/beszel.sock`.

## Uso diário

```bash
sudo docker compose ps
sudo docker compose logs --tail 30 pihole
sudo docker compose pull && sudo docker compose up -d
```

Para agir em um só serviço, acrescente o nome dele ao final do comando.

## Fora do Git

`.env` e a pasta `/dados` da placa não são versionados e precisam de backup próprio.
