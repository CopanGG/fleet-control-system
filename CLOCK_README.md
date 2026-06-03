# ⏰ Relógio Digital Global

Um relógio digital otimizado e responsivo que exibe a hora em múltiplos fusos horários simultaneamente. Perfeito para gerenciar operações em diferentes regiões.

## 🎯 Características

- **⚡ Otimizado**: Atualização eficiente a cada segundo com renderização inteligente
- **🌍 Múltiplos Fusos Horários**: Suporte para 30+ fusos horários em todo o mundo
- **💾 Persistência**: Salva suas preferências no localStorage
- **📱 Responsivo**: Design adaptável para desktop, tablet e mobile
- **🎨 Interface Moderna**: Design limpo com gradientes e transições suaves
- **🔧 Gerenciamento Dinâmico**: Adicione e remova fusos horários facilmente
- **🌐 Internacionalizado**: Suporte para português brasileiro

## 📋 Fusos Horários Disponíveis

### Americas
- São Paulo (BRT)
- Nova York (EST/EDT)
- Los Angeles (PST/PDT)
- Denver (MST/MDT)
- Chicago (CST/CDT)
- Vancouver (PST/PDT)
- Toronto (EST/EDT)
- México City (CST)
- Buenos Aires (ART)

### Europe
- Londres (GMT/BST)
- Paris (CET/CEST)
- Berlin (CET/CEST)
- Madrid (CET/CEST)
- Roma (CET/CEST)
- Moscou (MSK)
- Istambul (EET)

### Africa
- Cairo (EET)
- Johannesburgo (SAST)
- Lagos (WAT)

### Asia
- Tóquio (JST)
- Xangai (CST)
- Hong Kong (HKT)
- Singapura (SGT)
- Bangkok (ICT)
- Dubai (GST)
- Índia (IST)
- Seul (KST)

### Oceania
- Sydney (AEST/AEDT)
- Melbourne (AEST/AEDT)
- Auckland (NZST/NZDT)

## 🚀 Como Usar

### 1. Abrir o Relógio
Simplesmente abra o arquivo `digital-clock.html` no navegador:
```bash
# Com live server (recomendado)
open digital-clock.html

# Ou acesse via GitHub Pages se integrado ao repositório
https://copangg.github.io/fleet-control-system/digital-clock.html
```

### 2. Adicionar um Fuso Horário

1. Digite o **nome da cidade** no campo de entrada
2. Selecione o **fuso horário** no dropdown
3. Clique em **"+ Adicionar"** ou pressione Enter

**Exemplo**: 
- Nome: "Singapore"
- Fuso: "Singapura (SGT)"

### 3. Remover um Fuso Horário

Clique no botão **"Remover"** do relógio que deseja deletar.

### 4. Restaurar Padrão

Clique em **"↺ Restaurar Padrão"** para voltar às 4 cidades padrão:
- São Paulo
- Nova York
- Londres
- Tóquio

### 5. Atualizar Manualmente

Clique em **"🔄 Atualizar Agora"** para forçar uma atualização imediata.

## 💻 Tecnologias Utilizadas

- **HTML5**: Estrutura semântica
- **CSS3**: Styling com gradientes, flexbox e grid
- **JavaScript (Vanilla)**: Sem dependências externas
- **Intl API**: Para formatação de datas e horas com suporte a fusos horários
- **LocalStorage**: Para persistência de dados

## 🏗️ Arquitetura

### ClockManager Class
Gerencia toda a lógica do relógio:

```javascript
class ClockManager {
  - loadTimezones()      // Carrega do localStorage
  - saveTimezones()      // Salva no localStorage
  - getTimeInTimezone()  // Obtém hora formatada
  - addTimezone()        // Adiciona novo fuso
  - removeTimezone()     // Remove fuso
  - render()             // Renderiza os relógios
  - startAutoUpdate()    // Inicia atualização automática
}
```

## 🎨 Paleta de Cores

- **Gradiente Principal**: `#667eea` → `#764ba2`
- **Texto Primário**: `#333` (escuro)
- **Texto Secundário**: `#666` (cinza)
- **Botão Remover**: `#ff6b6b` (vermelho)
- **Botão Restaurar**: `#ff9f43` (laranja)

## 📊 Otimizações

1. **Renderização Eficiente**
   - Atualiza apenas quando necessário
   - Usa `setInterval` otimizado com limpeza automática
   - DOM manipulation minimizado

2. **Performance**
   - Nenhuma dependência externa
   - Arquivo único (~15KB)
   - Carregamento instantâneo

3. **Responsividade**
   - Grid layout adaptável
   - Mobile-first approach
   - Touch-friendly buttons

## 🔐 Armazenamento

Os dados são salvos localmente no navegador:
```javascript
localStorage.getItem('timezones')
// Formato: [{ city: 'São Paulo', tz: 'America/Sao_Paulo' }, ...]
```

Limpe os dados com:
```javascript
localStorage.removeItem('timezones')
```

## 🐛 Troubleshooting

### Relógio não atualiza?
- Recarregue a página (F5)
- Clique em "🔄 Atualizar Agora"
- Verifique se JavaScript está habilitado

### Fuso horário não aparece?
- Verifique se o fuso não foi adicionado em duplicata
- Tente com um nome diferente (ex: "São Paulo" em vez de "SP")

### LocalStorage não funciona?
- Verifique se o navegador suporta localStorage
- Desative modo privado/incógnito
- Limpe dados de navegação

## 📱 Responsividade

| Device | Breakpoint | Layout |
|--------|-----------|--------|
| Desktop | > 768px | 4+ colunas |
| Tablet | 600-768px | 2-3 colunas |
| Mobile | < 600px | 1 coluna |

## 🔄 Fluxo de Atualização

```
1. Carrega timezones do localStorage
2. Renderiza cards
3. Inicia interval de 1 segundo
4. A cada segundo:
   - Obtém hora em cada fuso
   - Re-renderiza cards
   - Atualiza DOM
5. Ao sair da página:
   - Limpa interval
   - Salva dados
```

## 📝 Exemplo de Uso em Produção

Para integrar em um sistema de gerenciamento de frota:

```html
<!-- Incorporar como iframe -->
<iframe src="digital-clock.html" 
        width="100%" 
        height="500" 
        frameborder="0">
</iframe>

<!-- Ou copiar código e integrar diretamente -->
```

## 🌐 Futuros Melhoramentos

- [ ] Sincronização via API para hora ntp
- [ ] Tema escuro automático
- [ ] Suporte a mais de 40 fusos horários
- [ ] Alerta de horário específico
- [ ] Exportação de relatórios
- [ ] Integração com API de localização
- [ ] Suporte a múltiplos idiomas

## 📄 Licença

Este projeto é parte do repositório `fleet-control-system`.

## 👤 Autor

Criado para o Fleet Control System por CopanGG.

---

**Última atualização**: Junho 2026
