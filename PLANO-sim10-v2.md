# Plano de alterações — ambiente da nova v2 do SIM10 (sa-east-1)

> **Work in progress.** Alterações propostas a partir do levantamento do servidor atual (17/12/2026), para que o `webserver-setup` reproduza o ambiente consagrado e sirva de base ao servidor da nova v2 em `sa-east-1`. Execução prevista para uma das últimas etapas do programa da nova v2 (plano-mestre em `sim10-v2.com`, `docs/migracao-legado/`).

## Itens

- [ ] **1. Configurações consagradas versionadas** em `config/` e aplicadas pelo setup: fail2ban (`jail.local`, filtros `nginx-scan` e `nginx-scan-instant`, ação `nginx-deny` que bloqueia no Nginx), `nginx.conf` (IP real, cabeçalhos de segurança, TLS 1.2/1.3, `server_tokens off`, lista de bloqueio), pool do PHP-FPM, `99-uploads.ini`, endurecimento do SSH, regras do UFW, unattended-upgrades.
- [ ] **2. Faixas do Cloudflare numa fonte única**, usada pelo `set_real_ip_from` do Nginx (hoje `0.0.0.0/0`) e pelo `s10ip`.
- [ ] **3. `create-site.sh` unificado com `~/bin/create-vhost.sh`** do servidor: aliases de domínio, versão de PHP, `--laravel`, rollback se o `nginx -t` falhar, `client_max_body_size` como parâmetro (hoje 100M no Nginx × 600M no PHP).
- [ ] **4. Só PHP moderno:** remover PHP 5.6, 7.4 e `composer56` de todos os scripts e do README; instalar **8.4 e 8.6** (a mais nova no Sury para Debian 13 em 17/12/2026 — confirmar a disponibilidade das extensões, em especial `imagick`).
- [ ] **5. Setup com o que hoje é instalado à mão** e a aplicação precisa: `imagemagick` (com a política de recursos atual), `awscli` v2, `fail2ban`; logrotate de `/sistemas/logs`; um só Node (hoje convivem NVM e apt).
- [ ] **6. Legado opcional:** `create-mysql57-container.sh` fora do fluxo padrão.
- [ ] **7. `s10ip` no repositório**, com o ID do security group como parâmetro.
- [ ] **8. README atualizado:** UFW ativo na prática, novas opções, `s10ip`, só PHP moderno.

## Teste

- `bash -n` e `shellcheck` em todos os scripts.
- Configurações num contêiner `debian:trixie`: `nginx -t`, `php-fpm8.4 -t`, `fail2ban-client -t`.
- Teste completo do setup na criação do ambiente de homologação em `sa-east-1`.
