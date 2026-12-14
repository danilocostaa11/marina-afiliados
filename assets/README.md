# Assets da Marina

Arquivos binários (rosto oficial, foto de perfil, capa, vídeos e clipes da extratora W3) não sobem pela integração do Caju, que só faz push de texto UTF-8.

## Como popular esta pasta (uma vez, na máquina do Danilo)

1. Baixar o kit de assets e o ZIP da extratora enviados pelo Caju no chat em 14/12/2026.
2. Descompactar os arquivos dentro desta pasta `assets/`.
3. Commitar e dar push (recomendado Git LFS para os MP4/PNG grandes):
   - `git lfs install`
   - `git lfs track "*.mp4" "*.png" "*.jpg"`
   - `git add .gitattributes assets && git commit -m "Assets da Marina" && git push`

Depois disso, Codex e OpenBot pegam os assets direto do repo.

## Inventário esperado

- marina_rosto_oficial.png — rosto oficial v4
- marina-foto-perfil.jpg — foto dos perfis @achou.marina
- capa-reels-extratora.jpg
- legendas-reels.ass — tempos das legendas do vídeo aprovado
- marina-extratora-w3-reels-v2-29s.mp4 / marina-extratora-w3-tiktok-v2-29s.mp4 — vídeos aprovados
- clipes hook/demo/CTA da extratora (voz aprovada embutida; sem áudio solto)
