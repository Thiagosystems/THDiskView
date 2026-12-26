# TH DiskView

**Veja tudo que está ocupando espaço no seu disco — e exclua rápido.**
Analisador de disco para Windows com mapa visual (treemap), estatística por tipo de arquivo, limpeza rápida de lixo e dicas que explicam o que é cada pasta e se pode apagar.

> 🇺🇸 English version: [README.md](README.md)

![plataforma](https://img.shields.io/badge/plataforma-Windows%2010%2F11-blue) ![.NET](https://img.shields.io/badge/.NET-8-512BD4) ![licença](https://img.shields.io/badge/licen%C3%A7a-MIT-green)

---

## Funções

| | |
|---|---|
| **Mapa visual** | Treemap: quanto maior o bloco, mais espaço ocupa. Cores por tipo (vídeo, imagem, áudio, compactado, programa, documento, dados de jogo) e bloco de *Espaço livre*. Duplo clique entra na pasta; passe o mouse para ver detalhes. |
| **Pastas e arquivos** | Ordenado por tamanho, com barra de %, quantidade de arquivos e data. Caminho clicável no topo. |
| **Coluna "O que é?"** | Dicionário com ~70 pastas/arquivos conhecidos (D3DSCache, WinSxS, node_modules, hiberfil.sys, cache de shaders da Steam...) com etiqueta: 🟢 seguro · 🟠 cuidado · 🔴 não apague. |
| **1000 maiores arquivos** | Os maiores arquivos do disco inteiro numa lista só. |
| **Tipos de arquivo** | Tamanho e quantidade por extensão. Duplo clique mostra os maiores arquivos daquele tipo. |
| **Limpeza rápida** | Mede e limpa lixo conhecido: temporários, cache de shaders DirectX/NVIDIA/AMD, downloads do Windows Update, Otimização de Entrega, despejos de falha, relatórios de erro, cache do Chrome/Edge e (opcional) o arquivo de hibernação. Arquivos em uso são pulados. |
| **Exclusão rápida** | `Del` → Lixeira · `Shift+Del` → permanente. Seleção múltipla, confirmação, aviso extra em pastas do sistema e recálculo se a exclusão for parcial. |
| **Esvaziar Lixeira** | Mostra o tamanho da Lixeira e esvazia com um clique (mandar para a Lixeira não libera espaço). |
| **Filtros** | `nome` · `*.mp4;*.mkv` · `>500mb` · `<2gb` · `>90d` (modificado há mais de 90 dias) — dá para combinar: `*.mp4 >1gb >180d`. |
| **Escaneamento rápido** | `FindFirstFileEx` nativo com *large fetch* + varredura paralela. Junções/links não são seguidos (sem contar em dobro). Suporta caminhos longos. |

## Atalhos

| Tecla | Ação |
|---|---|
| `F5` | Reescanear |
| `Ctrl+F` | Ir para o filtro (`Esc` limpa) |
| `Enter` / duplo clique | Entrar na pasta |
| `Backspace` | Voltar um nível |
| `Del` | Enviar para a Lixeira |
| `Shift+Del` | Excluir permanentemente |
| Botão direito | Abrir, mostrar no Explorer, copiar caminho, reescanear pasta, excluir |

## Como compilar

Requisitos: Windows 10/11 64 bits.

1. Baixe/clone este repositório.
2. Rode o **`BUILD.bat`** — ele instala o .NET 8 SDK pelo `winget` se faltar e gera um executável único.
3. Abra `publish\THDiskView.exe` (pede administrador para conseguir ler todas as pastas).

Compilação manual:

```bat
dotnet publish -c Release -o publish
```

## Segurança

- O que é apagado com `Del` vai para a Lixeira e pode ser restaurado.
- `Shift+Del`, *Limpeza rápida* e *Esvaziar Lixeira* **não têm volta**.
- Itens em `Windows`, `Arquivos de Programas`, `ProgramData` ou marcados com 🔴 mostram aviso extra. Desinstale programas e jogos pelo Windows/launcher em vez de apagar a pasta.
- Desativar a hibernação também desliga a Inicialização Rápida. Para reativar: `powercfg /h on`.

## Estrutura do projeto

```
Core.cs         Modelo de nós, scanner nativo, maiores arquivos, estatística por extensão, exclusão/Lixeira
Treemap.cs      Controle do mapa visual (treemap squarified, renderização com DrawingVisual)
Known.cs        Dicionário "O que é?" de pastas conhecidas
Cleaner.cs      Itens da limpeza rápida
MainWindow.*    Interface
App.xaml        Tema escuro
```

## Licença

MIT © Thiagosystems
