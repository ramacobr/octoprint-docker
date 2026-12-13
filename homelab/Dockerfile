# OctoPrint oficial (nova imagem em ghcr.io) com pacotes do Debian e do pip atualizados.
FROM ghcr.io/octoprint/octoprint:2.0.3
RUN apt-get update \
 && DEBIAN_FRONTEND=noninteractive apt-get upgrade -y \
 && rm -rf /var/lib/apt/lists/*
# O OctoPrint 2.0.3 declara tornado<6.6 e zeroconf==0.148, versões com falhas.
# A declaração é ajustada para as versões corrigidas; sem isso, um plugin que
# dependa do OctoPrint faz o pip reinstalar as antigas na pasta de plugins.
# O build falha se as linhas originais mudarem (ex.: ao trocar de versão).
RUN m=$(echo /usr/local/lib/python3.13/site-packages/octoprint-2.0.3.dist-info/METADATA) \
 && grep -qx 'Requires-Dist: tornado<6.6,>=6.5.5' "$m" \
 && grep -qx 'Requires-Dist: zeroconf==0.148' "$m" \
 && sed -i -e 's/^Requires-Dist: tornado<6.6,>=6.5.5$/Requires-Dist: tornado<6.7,>=6.6/' \
           -e 's/^Requires-Dist: zeroconf==0.148$/Requires-Dist: zeroconf<0.150,>=0.149.16/' "$m"
# PIP_USER=false: atualiza o Python da imagem, não a pasta de plugins do volume
RUN PIP_USER=false pip install --no-cache-dir --root-user-action=ignore --upgrade \
      pip "pillow>=13" "setuptools>=78.1.1" "wheel>=0.46.2" \
      "tornado>=6.6,<6.7" "zeroconf>=0.149.16,<0.150" \
 && pip check
