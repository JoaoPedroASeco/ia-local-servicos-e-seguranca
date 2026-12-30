# Fontes

As medições deste repositório são do projeto, feitas em dezembro de 2026 num computador só. O código que as sustenta está em [ia-local](https://github.com/JoaoPedroASeco/ia-local) (pastas `servicos`, `plataforma`, `central`, `chat`, `caixa` e `busca`) e em [ia-local-assistente](https://github.com/JoaoPedroASeco/ia-local-assistente) (`src/vigia.ts`, `src/backup.ts`, `src/health.ts`, `src/llm/cap.ts`). O que vem de fora está abaixo.

## Windows e placa de vídeo

- [CUDA dentro de um serviço do Windows](https://forums.developer.nvidia.com/t/cuda-from-a-windows-service/35546), fórum da NVIDIA (antigo)
- [Serviço que não enxerga as placas](https://forums.developer.nvidia.com/t/windows-service-failed-to-detect-and-read-properties-all-gpus-by-cudagetdevicecount-and-getpro/32579), fórum da NVIDIA (antigo)
- [Comparativo entre Servy, NSSM e WinSW](https://earezki.com/ai-news/2026-01-26-servy-vs-nssm-vs-winsw/)
- [WinSW](https://github.com/winsw/winsw)

## llama.cpp

- [Repositório](https://github.com/ggml-org/llama.cpp) e [política de segurança](https://github.com/ggml-org/llama.cpp/security)
- [Defeito do modo roteador no Windows, nº 32580](https://github.com/ggml-org/llama.cpp/issues/32580)
- [Memória presa no modo de sono, nº 25570](https://github.com/ggml-org/llama.cpp/issues/25570) e a [proposta nº 25271](https://github.com/ggml-org/llama.cpp/pull/25271), fechada sem entrar
- [Conserto do sono com pedido em andamento, nº 32133](https://github.com/ggml-org/llama.cpp/pull/32133)
- [CVE-2026-43631](https://nvd.nist.gov/vuln/detail/CVE-2026-43631), no NVD

## Acesso remoto

- [Tailscale Serve](https://tailscale.com/docs/features/tailscale-serve) e [Tailscale Funnel](https://tailscale.com/docs/features/tailscale-funnel)
- [Tailscale sem usuário conectado](https://tailscale.com/docs/how-to/run-unattended)
- [Comparativo do NetBird com a Cloudflare](https://netbird.io/knowledge-hub/netbird-reverse-proxy-vs-cloudflare) e [comparativo do Tailscale com o Cloudflare Access](https://tailscale.com/compare/cloudflare-access), ambos de concorrentes

## Incidentes e cadeia de suprimentos

- [Nota da Cloud Security Alliance sobre servidores Ollama expostos](https://labs.cloudsecurityalliance.org/research/csa-research-note-exposed-ollama-third-party-occupation-2026/), com base em estudo da Rapid7 de novembro de 2026
- [Registro das versões infectadas do LiteLLM](https://osv.dev/vulnerability/MAL-2026-2144) e o [relato das imagens infectadas](https://github.com/BerriAI/litellm/issues/47826)

## Promoção de versões

- [Implantação controlada no Red Hat OpenShift AI](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/deploy_models_using_distributed_inference_with_llm-d/controlled-deployment_distributed-inference)

## Sem link

- **ngrok, plano gratuito:** os limites foram lidos na página do serviço em 17/12/2026, sem guardar o endereço.
- **CVE-2026-25253 (OpenClaw):** aviso publicado no GitHub em 02/02/2026. A pesquisa sobre agentes está em [ia-local-agentes-proativos](https://github.com/JoaoPedroASeco/ia-local-agentes-proativos).
