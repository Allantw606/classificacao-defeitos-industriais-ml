# Dados — Steel Plates Faults (UCI)

Esta pasta contém os dois arquivos oficiais da base **Steel Plates Faults**, exatamente como distribuídos pelo UCI Machine Learning Repository, **sem nenhuma alteração**.

| Arquivo | Conteúdo | Tamanho | SHA-256 |
|---|---|---|---|
| `Faults.NNA` | 1.941 linhas × 34 colunas, valores separados por tabulação, sem cabeçalho | 299.482 bytes | `08994f5b0185a8e6cc22afe9910fd36834990fb1ca30852ed79012a832fbff55` |
| `Faults27x7_var` | Nomes das 34 colunas, um por linha (27 medições + 7 tipos de defeito) | 497 bytes | `887dbfa140b48877b706865ef277550dc0203699243c600e24bfe8b090a9a953` |

## Origem

- Página oficial: <https://archive.ics.uci.edu/dataset/198/steel+plates+faults>
- Download direto: <https://archive.ics.uci.edu/static/public/198/steel+plates+faults.zip>
- Citação: Buscema, M., Terzi, S. & Tastle, W. (2010). *Steel Plates Faults* [Dataset]. UCI Machine Learning Repository. <https://doi.org/10.24432/C5J88N>
- Licença: Creative Commons Attribution 4.0 International (CC BY 4.0)

## Como conferir a integridade

```bash
# Linux/macOS
sha256sum dados/Faults.NNA dados/Faults27x7_var

# Windows (PowerShell)
Get-FileHash dados\Faults.NNA -Algorithm SHA256
```

Os valores devem ser iguais aos da tabela acima. O arquivo `.gitattributes` do repositório impede que o Git converta as quebras de linha desses arquivos.

## Estrutura

As 27 primeiras colunas são as medições de cada defeito (preditoras). As 7 últimas são binárias e indicam o tipo do defeito — exatamente uma delas vale 1 em cada linha:

`Pastry`, `Z_Scratch`, `K_Scatch`, `Stains`, `Dirtiness`, `Bumps`, `Other_Faults`

O nome `K_Scatch` está grafado assim no arquivo original e foi mantido.
