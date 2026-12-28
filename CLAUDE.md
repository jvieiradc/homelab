# Homelab: adblock em casa com Docker

Stack doméstica para uma placa ARM de baixo consumo, com dois serviços:

- **iSponsorBlockTV:** silencia e pula anúncios do YouTube na TV.
- **Pi-hole:** bloqueia anúncios e rastreadores por DNS no resto da casa.

Instalação e uso diário estão no `README.md`.

## Como trabalhar neste projeto

- Responda em português do Brasil.
- Entregue um passo de cada vez e aguarde confirmação.
- Deixe claro onde cada comando roda: no computador local ou na placa, via SSH.
- Valide recursos e configurações na documentação oficial antes de afirmar que existem.
- Prefira soluções open source, maduras e difundidas.
- Não use travessões em textos corridos.
- Peça confirmação antes de qualquer ação destrutiva ou que afete o DNS da casa.

## Ambiente

- Placa ARM de 32 bits com 512 MB de RAM, Armbian (Debian) e Docker Engine com Compose.
- Toda imagem precisa suportar `linux/arm/v7` e caber na memória disponível.
- A placa precisa de IP fixo ou reserva de DHCP.

## Convenções

- Um único `docker-compose.yml` na raiz, com todos os serviços.
- Dados persistentes em `/dados/<serviço>` na placa, fora do repositório.
- Segredos somente no `.env`, com um exemplo sem valores reais em `.env.example`.
- **Nunca versionar:** `.env`, senhas, o `config.json` do iSponsorBlockTV, as pastas de dados e o `CLAUDE.local.md`.
- IPs, MACs, usuários e detalhes da rede ficam só no `CLAUDE.local.md`.

## Notas técnicas

**iSponsorBlockTV**
- A descoberta automática da TV exige `network_mode: host`.
- O pareamento usa o código exibido no app do YouTube da TV.
- O anúncio ainda começa: o serviço o silencia e aperta "Pular" quando possível.

**Pi-hole**
- Não bloqueia anúncios do YouTube, pois anúncio e vídeo vêm dos mesmos domínios.
- A porta 53 do host precisa estar livre.
- Portas publicadas só em IPv4, para não expor um DNS aberto por IPv6 público.
- Não configurar um DNS público como secundário nos clientes: eles podem usá-lo e furar o bloqueio.
- Testar em um único aparelho antes de mudar o DNS da casa toda.

## Referências

- Docker no Debian: https://docs.docker.com/engine/install/debian/
- Pi-hole no Docker: https://docs.pi-hole.net/docker/
- iSponsorBlockTV: https://github.com/dmunozv04/iSponsorBlockTV
