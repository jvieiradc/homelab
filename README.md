# Homelab

Stack doméstica em um Orange Pi Zero (512 MB), com Armbian Debian 13 e Docker. Todos os serviços ficam no `docker-compose.yml` da raiz.

| Serviço | Função | Dados |
|---|---|---|
| `isponsorblocktv` | Silencia e pula anúncios do YouTube na TV | `/dados/isponsorblocktv/` |
| `pihole` | Bloqueia anúncios e rastreadores por DNS | `/dados/pihole/` |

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

## Uso diário

```bash
sudo docker compose ps
sudo docker compose logs --tail 30 pihole
sudo docker compose pull && sudo docker compose up -d
```

Para agir em um só serviço, acrescente o nome dele ao final do comando.

## Fora do Git

`.env` e a pasta `/dados` da placa não são versionados e precisam de backup próprio.
