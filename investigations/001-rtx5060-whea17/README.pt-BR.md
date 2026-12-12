# Caso 001 — RTX 5060: WHEA 17 no PCIe e tela preta

**Estado:** investigação aberta, resultados preliminares até 12/12/2026 às 14h22 (BRT). [English](README.md)

## Ambiente
Intel i5-12400F; Gigabyte B760M Gaming AC DDR4 rev. física 1.0; Zotac RTX 5060 Twin Edge OC 8 GB; 32 GB DDR4 XMP 3600 MT/s; Corsair CX650; Windows 11 Pro; NVIDIA 621.40; monitores HDMI e DisplayPort; OBS e AVerMedia GC311 G2 para PS5.

## Incidente e evidências
Em 12/12, ambos os monitores perderam vídeo sob carga leve. Caps Lock respondia; Win+Ctrl+Shift+B emitiu som sem recuperar vídeo. Reiniciar restaurou a imagem. O Monitor de Confiabilidade registrou LiveKernelEvent 1a8, que também pode ser provocado pelo próprio atalho de diagnóstico.

A consulta de 14 dias retornou 62 eventos corrigidos WHEA-Logger ID 17, todos no root port Intel VEN_8086 DEV_460D, BDF 0:1:0. A GPU está em 01:00.0. Um evento inspecionado apresentou status corrigível 0x1 (Receiver Error) e não corrigível 0x0. Isso não identifica sozinho o componente defeituoso.

Contagens anteriores às intervenções: 30/11: 4; 01/12: 3; 02/12: 1; 04/12: 1; 05/12: 31; 06/12: 15; 07/12: 1; 11/12: 3; 12/12: 3. Os primeiros registros coincidem com a instalação da GPU. Nos dias 5 e 6 houve uso do OBS; não há causalidade demonstrada.

## Intervenções
- PCIe Gen3 temporário: nenhum erro durante observação curta.
- Correção dos espaçadores da placa-mãe e reinstalação da GPU; PCIe Auto na BIOS F21c.
- GPU-Z (~7 min) e Hogwarts Legacy (~30 min) sem erros; um novo WHEA 17 às 10h49 durante ociosidade.
- Atualização via Q-Flash da F21c para F25; XMP 3600, Above 4G, ReBAR e PCIe Auto; gerenciamento de energia da plataforma e Native ASPM desabilitados. Driver NVIDIA mantido.
- PCIe 4.0 x8 sob carga observado no GPU-Z. Após configuração final, Hogwarts Legacy por cerca de 30 min. Consultas às 12h27 e 14h22 sem novos WHEA 17 desde a inicialização vigente. Sem nova tela preta relatada até o corte.

## Próximos passos
Uso normal e live de aproximadamente cinco horas com OBS/PS5 prevista para 13/12. Registrar uptime, sintomas e eventos. Se houver recorrência, isolar variáveis. [Procedimento de teste](TEST_RESULTS.md).

## Limitações e colaboração
Não é possível atribuir a melhora exclusivamente à BIOS: houve várias intervenções, período curto e ausência de teste cruzado. Dados transcritos da sessão de diagnóstico, sem logs brutos publicados ou verificação independente. Contribuições sobre firmware, integridade de sinal PCIe, estados de energia, drivers e hardware são bem-vindas nas Issues. Link do Reddit pendente.
