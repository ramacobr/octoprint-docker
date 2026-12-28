# OctoPrint oficial (nova imagem em ghcr.io) com pacotes do Debian e do pip atualizados.
FROM ghcr.io/octoprint/octoprint:2.0.3
# passwd e login.defs >= 4.17.5 corrigem a CVE-2026-150246; o build falha se não vierem.
# haproxy >= 3.0.11-1+deb13u6 corrige as CVE-2026-155440, 158572, 158573 e 158614.
RUN apt-get update \
 && DEBIAN_FRONTEND=noninteractive apt-get upgrade -y \
 && for p in passwd login.defs; do \
      dpkg --compare-versions "$(dpkg-query -W -f='${Version}' "$p")" ge '1:4.17.5-0+deb13u1' || exit 1; \
    done \
 && dpkg --compare-versions "$(dpkg-query -W -f='${Version}' haproxy)" ge '3.0.11-1+deb13u6' \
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
# O pip embute uma cópia do pkg_resources (setuptools 70.3.0), apontada com falhas.
# No Python 3.13 o pip usa importlib.metadata e não a carrega; ela é removida,
# junto com a entrada dela no inventário que os scanners leem.
RUN d=/usr/local/lib/python3.13/site-packages/pip/_vendor \
 && if [ -d "$d/pkg_resources" ]; then \
      rm -rf "$d/pkg_resources" \
   && sed -i '/^setuptools==/d' "$d/vendor.txt" \
   && python -c 'import json,sys; p=sys.argv[1]; b=json.load(open(p)); gone={c.get("bom-ref") for c in b["components"] if c["name"]=="setuptools"}; b["components"]=[c for c in b["components"] if c["name"]!="setuptools"]; b["dependencies"]=[dict(x, dependsOn=[r for r in x.get("dependsOn",[]) if r not in gone]) for x in b.get("dependencies",[]) if x.get("ref") not in gone]; json.dump(b, open(p,"w"), indent=2)' "$d/bom.cdx.json"; \
    fi \
 && PIP_USER=false pip list >/dev/null && PIP_USER=false pip check
