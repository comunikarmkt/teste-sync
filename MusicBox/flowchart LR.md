flowchart LR
A(Inicio) --> B{Tipo de Usuario}
B -->|Artista| C(Login Artista)
B -->|Contratante| D(Login Contratante)
C --> E{Credenciais OK?}
E -->|Sim| F(Painel Artista)
E -->|Nao| C
D --> G{Credenciais OK?}
G -->|Sim| H(Painel Contratante)
G -->|Nao| D
F --> I{Perfil Completo?}
I -->|Nao| J(Completar Perfil)
I -->|Sim| K(Aguardar Propostas)
J --> F
H --> L{Criar Solicitação?}
L -->|Sim| M(Preencher Briefing)
L -->|Nao| H
M --> N(Enviar para Curadoria)
N --> O(MusicBox: Analisar Briefing)
O --> P(MusicBox: Encontrar Artistas)
P --> Q(MusicBox: Enviar Proposta)
Q --> K
K --> R{Recebeu Proposta?}
R -->|Sim| S{Aceitar Proposta?}
R -->|Nao| K
S -->|Sim| T(Negociar Contrato)
S -->|Nao| K
T --> U(Contrato Assinado)
U --> F