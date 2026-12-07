<div align="center">

# KF Software

**Fábrica de produtos de software**

[kfsoft.com.br](https://kfsoft.com.br)

</div>

---

## Sobre

A **KF Software** projeta, desenvolve e mantém produtos de software próprios e para parceiros, do primeiro protótipo à operação em produção.

### O que fabricamos

- **Plataformas web**: sistemas SaaS e portais de gestão seguros e escaláveis.
- **Aplicativos móveis**: apps Android e iOS integrados aos seus sistemas.
- **APIs e integrações**: automação de processos e conexão entre sistemas.
- **Inteligência aplicada**: IA e análise de dados incorporadas aos produtos.

### Como trabalhamos

1. **Descoberta**: entender o problema e o que gera valor.
2. **Design**: protótipos rápidos para validar antes de codar.
3. **Desenvolvimento**: ciclos curtos, revisão de código e testes automatizados.
4. **Evolução**: monitoramento, suporte e melhoria contínua.

## Repositórios

Os repositórios dos nossos produtos são **privados**. Este repositório contém apenas o site institucional publicado em [kfsoft.com.br](https://kfsoft.com.br).

## Site (este repositório)

Página estática, sem build. Desde 07/12/2026 é servida pelo **servidor próprio** (Nginx), atrás do **Cloudflare**, no mesmo servidor do PharmaQ. O GitHub Pages fica desligado depois da virada.

| Arquivo | Função |
| --- | --- |
| `index.html` | Landing page (HTML + CSS + um script pequeno para o menu no celular, sem build) |
| `kf-logo-horizontal.svg` | Logo horizontal (cabeçalho e rodapé) |
| `kf-simbolo.svg` | Símbolo KF (ícone do site e ilustração) |
| `deploy/nginx/kfsoft.conf` | Configuração do Nginx no servidor (não é publicada no site) |
| `CNAME` | Domínio do antigo GitHub Pages (não é publicado no site) |

Para rodar localmente:

```bash
python3 -m http.server 8000
# abra http://localhost:8000
```

## Hospedagem

```text
Navegador ──HTTPS──> Cloudflare (nuvem laranja) ──HTTPS──> Nginx :443 ──> /srv/kfsoft/site (clone deste repositório)
```

- `kfsoft.com.br`: o site. `www.kfsoft.com.br` redireciona (301) para ele.
- O servidor é **compartilhado** com o PharmaQ e outro sistema. Cuidados (não mexer no firewall nem nos outros sites, sempre `sudo nginx -t` antes do reload): ver `docs/SERVIDOR_PROPRIO.md` no repositório `kfsoftw/pharmaq`.
- O firewall só aceita o Cloudflare na 443: registro DNS com nuvem cinza deixa o site inacessível, e não há Let's Encrypt (o certificado é de origem do Cloudflare).

### Publicar uma alteração

Depois do merge na `main`, no servidor:

```bash
sudo -u kfsoft git -C /srv/kfsoft/site pull --ff-only
```

O Nginx serve os arquivos na hora; não precisa reiniciar nada.

### Instalação (uma vez)

```bash
# Usuário e clone (o repositório é público: não precisa de chave)
sudo useradd --system --no-create-home --shell /usr/sbin/nologin kfsoft
sudo mkdir -p /srv/kfsoft && sudo chown kfsoft:kfsoft /srv/kfsoft
sudo -u kfsoft git clone https://github.com/kfsoftw/kfsoftw.github.io.git /srv/kfsoft/site

# Certificado de origem do Cloudflare (zona kfsoft.com.br: kfsoft.com.br e *.kfsoft.com.br),
# enviado do computador com scp para /etc/ssl/cloudflare/kfsoft.com.br.pem e .key (chave com chmod 600)

# Nginx
sudo cp /srv/kfsoft/site/deploy/nginx/kfsoft.conf /etc/nginx/sites-available/
sudo ln -s /etc/nginx/sites-available/kfsoft.conf /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx || sudo rm /etc/nginx/sites-enabled/kfsoft.conf
```

### DNS e Cloudflare (zona `kfsoft.com.br`)

| Tipo | Nome | Valor | Proxy |
| --- | --- | --- | --- |
| A | `@` | IP do servidor | Ligado (nuvem laranja) |
| A | `www` | IP do servidor | Ligado (nuvem laranja) |

SSL/TLS em **Full (strict)** e **Always Use HTTPS** ligado. O `lifeos.kfsoft.com.br` (LifeOS, hoje no Render) fica como está até a mudança dele.

## Contato

contato@kfsoft.com.br
