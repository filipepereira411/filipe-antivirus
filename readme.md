# Filipe Antivírus

Aplicação single-file (`index.html`, sem build nem dependências) inspirada no 360 Total Security, da PAP de Filipe Pereira (FLDA).

## Funcionalidades
- **Autenticação local** (localStorage): Entrar / Registo / Esqueci-me da palavra-passe / Terminar sessão. Conta demo: `admin` / `admin`.
- **Dashboard**: estado de proteção, verificação rápida, verificação completa, limpeza de lixo.
- **Verificação**: barra de progresso, lista de ameaças detetadas e botão «Remover».
- **Quarentena**: restaurar ou eliminar itens isolados.
- **Ferramentas**: interruptores de proteção em tempo real, firewall, navegador, atualizações e avisos (inclui o controlo de popups).
- **Descarregar**: botões **EXE (Windows)** e **APK (Android)** que descarregam o manifesto de instalação e ligam às Releases do GitHub para os binários.

## Onde está sincronizado (sempre atual)
| Sítio | Caminho / URL |
| --- | --- |
| Pasta principal | `C:\Users\JCPereira\Desktop\Filipe Pereira\Filipe Antivírus\index.html` |
| Cópia na raiz | `C:\Users\JCPereira\Desktop\Filipe Pereira\index.html` |
| GitHub | `filipepereira411/filipe-antivirus` → `index.html` (ramo `main`) |
| Vercel CLI | projeto `filipe-antivirus` (equipa `flda-2`) → https://filipe-antivirus.vercel.app |
| Backuper | `backuper.html` (pasta, GitHub e Vercel) |

## Nota de backup (01/01/2027)
Foi feita uma **tentativa de backup** via `backuper.html` para **todos** os GitHub (`filipepereira411`) e **todos** os Vercel CLI (`flda-2` e `flda-3`), depois de os domínios `filipecams`, `filipecams-2`, `filipecams-3` e `filipesyncs` terem ficado em 404. O `.gitignore` mantém `.env*`, `.vercel`, `node_modules/`, `data/` e `*.log` fora, sem ignorar `index.html`, `backuper.html` nem este `readme.md`.

## Atualizar tudo (PowerShell)
```powershell
$dir = 'C:\Users\JCPereira\Desktop\Filipe Pereira\Filipe Antivírus'
Copy-Item "$dir\index.html" 'C:\Users\JCPereira\Desktop\Filipe Pereira\index.html' -Force

# GitHub (gh - filipepereira411)
$sha = gh api 'repos/filipepereira411/filipe-antivirus/contents/index.html' --jq '.sha'
$body = @{ message='atualiza index.html'; content=[Convert]::ToBase64String([IO.File]::ReadAllBytes("$dir\index.html")); sha=$sha } | ConvertTo-Json -Compress
$body | gh api 'repos/filipepereira411/filipe-antivirus/contents/index.html' -X PUT --input -

# Vercel CLI (conta autenticada flda-3; projetos na equipa flda-2)
Push-Location $dir
vercel.cmd link --yes --project=filipe-antivirus --scope=flda-2
vercel.cmd deploy --prod --yes
Pop-Location
```
