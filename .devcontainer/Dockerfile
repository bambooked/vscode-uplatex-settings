FROM debian:bookworm-slim

ENV DEBIAN_FRONTEND=noninteractive
ENV LANG=ja_JP.UTF-8
ENV TZ=Asia/Tokyo

RUN apt-get update && apt-get install -y --no-install-recommends \
   git \
   locales \
   fonts-ipaexfont \
   texlive-base \
   texlive-lang-japanese \
   texlive-latex-recommended \
   texlive-latex-extra \
   texlive-fonts-recommended \
   texlive-extra-utils \
   latexmk \
   && sed -i -e 's/# ja_JP.UTF-8 UTF-8/ja_JP.UTF-8 UTF-8/' /etc/locale.gen \
   && locale-gen \
   && ln -sf /usr/share/zoneinfo/Asia/Tokyo /etc/localtime \
   && apt-get clean \
   && rm -rf /var/lib/apt/lists/*

# upLaTeX の横書きで IPAex を UniJIS-UTF16-H 経由で埋め込むと、
# 「揃」など一部の文字が豆腐（☒）になるため、Unicode の cmap を直接使う指定に置き換える
RUN sed -i -E 's/[[:space:]]UniJIS-(UTF16|UCS2)-H[[:space:]]/\tunicode\t/' \
      /usr/share/texlive/texmf-dist/fonts/map/dvipdfmx/ptex-fontmaps/ipaex/uptex-ipaex.map \
   && kanji-config-updmap-sys ipaex

COPY .latexmkrc /root/.latexmkrc

WORKDIR /workdir

CMD ["bash"]