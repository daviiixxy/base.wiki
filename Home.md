# 🏠 CoreHub - Sistema de Automação Inteligente

> **Sistema de Automação com iMCP HTNB32L**  
> **Central de Decisão e Controle IoT via NB-IoT**

[![iMCP](https://img.shields.io/badge/iMCP-HTNB32L-blue.svg)](https://www.ht.com/imcp)
[![NB-IoT](https://img.shields.io/badge/NB--IoT-Conectividade%20Celular-green.svg)](https://www.3gpp.org/technologies/nb-iot)
[![MQTT](https://img.shields.io/badge/MQTT-Protocolo%20IoT-orange.svg)](https://mqtt.org/)
[![FreeRTOS](https://img.shields.io/badge/FreeRTOS-Sistema%20Tempo%20Real-red.svg)](https://www.freertos.org/)

---

## 🎯 Visão Geral

O **CoreHub** é um sistema central de automação inteligente baseado no **iMCP HTNB32L**, utilizando **NB-IoT** para comunicação celular de baixo consumo. O projeto demonstra a aplicação prática de conceitos de **IoT**, **sistemas embarcados** e **comunicação MQTT**, gerenciando múltiplos ambientes simultaneamente através de uma **Máquina de Estados Finita (FSM)** robusta.

### 🌟 Características Principais

- **🤖 Automação Inteligente**: Controle automático de ar condicionado, alarmes e iluminação
- **📡 Comunicação NB-IoT**: Conectividade celular otimizada para IoT
- **🏢 Multi-Ambiente**: Suporte simultâneo a múltiplos ambientes
- **🛡️ Sistema Robusto**: Watchdog e proteções contra travamentos
- **⚡ Performance Otimizada**: Execução eficiente em sistemas embarcados
- **📊 Monitoramento**: Logs essenciais e status de saúde

---

## 🏗️ Arquitetura do Sistema

```
┌─────────────────────────────────────────────────────────────┐
│                    CoreHub - Sistema IoT                    │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │   Externo   │  │  Mesanino   │  │Prototipagem │          │
│  │  Ambiente   │  │  Ambiente   │  │  Ambiente   │          │
│  └─────────────┘  └─────────────┘  └─────────────┘          │
├─────────────────────────────────────────────────────────────┤
│                    FSM - Máquina de Estados                 │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │   Estado    │  │   Estado    │  │   Estado    │          │
│  │   IDLE      │  │   ALARM     │  │   AC_CTRL   │          │
│  └─────────────┘  └─────────────┘  └─────────────┘          │
├─────────────────────────────────────────────────────────────┤
│                    MQTT - Comunicação                       │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │ SmartDoor   │  │ SenseClima  │  │ AirControl  │          │
│  │ (Porta/Luz) │  │ (Temp/Umid) │  │ (Ar Cond.)  │          │
│  └─────────────┘  └─────────────┘  └─────────────┘          │
├─────────────────────────────────────────────────────────────┤
│                    NB-IoT - Rede Celular                    │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │   Banda 28  │  │ APN IoT     │  │ PSM Mode    │          │
│  │   LTE Cat   │  │ Datatem     │  │ Power Save  │          │
│  └─────────────┘  └─────────────┘  └─────────────┘          │
└─────────────────────────────────────────────────────────────┘
```

---


## 📚 Documentação Completa

### 🚀 Quick Start - Início Rápido

- **[🏗️ Arquitetura](Architecture)** - Visão geral da arquitetura do sistema
- **[🔄 Fluxogramas](Flowcharts)** - Diagramas de fluxo e estados
- **[⚙️ Configuração](Hardware-Setup)** - Guia de configuração detalhado
- **[🚀 Guia de Uso](Usage-Guide)** - Como usar, build, run e testar com simuladores 

### 📋 Especificações Técnicas

- **[📊 Especificações Técnicas](https://github.com/daviiixxy/base/blob/dev/Docs/Firmware/SPECIFICATIONS.md)** - Requisitos funcionais, hardware e protocolos
- **[📈 Performance](https://github.com/daviiixxy/base/blob/dev/Docs/Firmware/DIAGRAMS.md)** - Diagramas e métricas de performance


### 💻 Desenvolvimento

- **[🔧 Explicação do Código](https://github.com/daviiixxy/base/blob/dev/Docs/Firmware/COREHUB_CODE_EXPLANATION.md)** - Estrutura de dados, estados da FSM, inicialização


### 🧪 Simuladores

- **[🤖 SmartDoor Simulator](https://github.com/daviiixxy/base/blob/dev/Software/Testing/Publishers/SmartDoor/README.md)** - Simulação de porta (OPEN/CLOSED) e luz (ON/OFF), recepção de comandos de buzzer
- **[🌡️ SenseClima Simulator](https://github.com/daviiixxy/base/blob/dev/Software/Testing/Publishers/SenseClima/README.md)** - Simulação de temperatura e umidade com curva diária realista (14°C - 30°C)
- **[❄️ AirControl Simulator](https://github.com/daviiixxy/base/blob/dev/Software/Testing/Publishers/AirControl/README.md)** - Controle de power (ON/OFF) e temperatura (16-32°C), múltiplos equipamentos

### 🔗 Recursos Externos

- **[📚 Documentação Técnica HTNB32L](https://github.com/htmicron/HTNB32L-XXX-SDK/tree/main)** - SDK e documentação oficial do microcontrolador

---




## 🔧 Tecnologias Utilizadas

| Tecnologia | Versão | Propósito |
|------------|--------|-----------|
| **FreeRTOS** | 10.x | Sistema operacional em tempo real |
| **MQTT** | 3.1.1 | Protocolo de comunicação IoT |
| **NB-IoT** | LTE Cat-NB1 | Conectividade celular |
| **C** | C99 | Linguagem de programação |
| **GCC** | 9.x | Compilador |

---

## 📊 Status do Projeto

- ✅ **CoreHub FSM**: Implementado e testado
- ✅ **MQTT Integration**: Funcionando
- ✅ **NB-IoT Connectivity**: Operacional
- ✅ **Multi-Ambiente**: Suporte completo
- ✅ **Watchdog System**: Proteções ativas

- 🔄 **Documentation**: Em constante melhoria
- 🔄 **Testing**: Testes automatizados em desenvolvimento


---


## 🙏 Agradecimentos

- **FreeRTOS Community** - Sistema operacional
- **MQTT Community** - Protocolo de comunicação

- **Contribuidores** - George, Paulo
- **Orientadores** - Rafael, Wesley, Manoel

---

<div align="center">

**CoreHub** - Sistema de Automação Inteligente  
**Plataforma iMCP HTNB32L com NB-IoT**

[![GitHub stars](https://img.shields.io/github/stars/daviiixxy/base?style=social)](https://github.com/daviiixxy/base)
[![GitHub forks](https://img.shields.io/github/forks/daviiixxy/base?style=social)](https://github.com/daviiixxy/base)
[![GitHub issues](https://img.shields.io/github/issues/daviiixxy/base)](https://github.com/daviiixxy/base/issues)

</div> 