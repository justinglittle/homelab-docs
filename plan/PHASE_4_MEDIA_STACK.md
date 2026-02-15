# Phase 4: Media Stack

> Deploy ComfyUI, ComfyOL, and Presenton

## Goal

Add image generation and presentation capabilities:
- ComfyUI: Full AI image generation
- ComfyOL: Lightweight image API
- Presenton: Presentation tool

## 4.1 ComfyUI

```yaml
# stacks/media/comfyui/docker-compose.yml
services:
  comfyui:
    image: comfyanonymous/comfyui:latest
    container_name: comfyui
    restart: always
    networks:
      - homelab_core
      - homelab_media
    ports:
      - "8188:8188"
    volumes:
      - /mnt/volumes/comfyui/models:/models
      - /mnt/volumes/comfyui/output:/output
      - /mnt/volumes/comfyui/extra:/extra
    environment:
      - COMFYUI_PORT=8188
      - PYTORCH_CUDA_ALLOC_CONF=max_split_size_mb:512
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.comfyui.rule=Host(`comfyui.justinglittle.com`)"
      - "traefik.http.routers.comfyui.entrypoints=websecure"
      - "traefik.http.routers.comfyui.tls.certresolver=cloudflare"

networks:
  homelab_core:
    external: true
  homelab_media:
    name: homelab_media
    driver: bridge
```

### ComfyUI Models to Download
- Checkpoint models (SDXL, SD 1.5)
- VAE
- LoRA
- ControlNet

### Workflows to Create
- Text-to-image (SDXL)
- Image-to-image
- Inpainting
- ControlNet poses

## 4.2 ComfyOL

```yaml
# stacks/media/comfyol/docker-compose.yml
services:
  comfyol:
    image: yiw/ComfyOL:latest
    container_name: comfyol
    restart: always
    networks:
      - homelab_core
      - homelab_media
    ports:
      - "3003:3000"
    volumes:
      - /mnt/volumes/comfyol/models:/models
      - /mnt/volumes/comfyol/output:/output
    environment:
      - COMFYOL_HOST=0.0.0.0:3000

networks:
  homelab_core:
    external: true
  homelab_media:
    external: true
```

### ComfyOL Features
- Lightweight API wrapper
- REST API for text-to-image
- Queue management
- Status polling

## 4.3 Presenton

```yaml
# stacks/media/presenton/docker-compose.yml
services:
  presenton:
    image: presenton/presenton:latest
    container_name: presenton
    restart: always
    networks:
      - homelab_core
      - homelab_media
    ports:
      - "3004:3000"
    volumes:
      - /mnt/volumes/presenton/data:/data
    environment:
      - PRESENTER_HOST=0.0.0.0:3000
      - PRESENTER_UPLOAD_DIR=/data/uploads
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.presenton.rule=Host(`present.justinglittle.com`)"
      - "traefik.http.routers.presenton.entrypoints=websecure"
      - "traefik.http.routers.presenton.tls.certresolver=cloudflare"

networks:
  homelab_core:
    external: true
  homelab_media:
    external: true
```

## 4.4 N8N Integration

### Webhook for Image Generation

Create N8N workflow to handle image generation requests:

```json
{
  "name": "Image Generation",
  "nodes": [
    {
      "parameters": {
        "httpMethod": "POST",
        "path": "generate-image",
        "responseMode": "onReceived"
      },
      "id": "webhook",
      "name": "Webhook",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 2
    },
    {
      "parameters": {
        "url": "http://comfyui:8188/prompt",
        "bodyParameters": {
          "parameters": [
            {
              "name": "prompt",
              "value": "={{ $json.prompt }}"
            }
          ]
        }
      },
      "id": "comfyui",
      "name": "Call ComfyUI",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4
    }
  ]
}
```

### OpenWebUI Integration

Add ComfyUI as a tool in OpenWebUI:
1. Go to Admin Settings > Tools
2. Enable ComfyUI
3. Configure API endpoint: `http://comfyui:8188`

## 4.5 Jeff Integration

### Image Generation Panel

Jeff `/image` route should:
1. Accept prompt input
2. Send to N8N webhook or ComfyUI directly
3. Poll for completion
4. Display result
5. Allow download

## Validation Checklist

- [ ] ComfyUI running and accessible
- [ ] Can generate test image
- [ ] ComfyOL API working
- [ ] Presenton accessible
- [ ] N8N webhook triggers generation
- [ ] OpenWebUI can invoke image generation
- [ ] Jeff image panel works

## Post-Phase 4 Checklist

- [ ] Downloaded necessary models
- [ ] Created common workflows
- [ ] Tested N8N integration
- [ ] Tested OpenWebUI integration
- [ ] Documented image generation usage

---

*Last Updated: 2026-02-15*
