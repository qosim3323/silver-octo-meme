FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
# Xarita faylini build paytida avtomatik yuklab oladi (xato bo'lsa ham build to'xtamaydi)
RUN apk add --no-cache curl \
 && ( curl -fsSL "https://cdn.jsdelivr.net/gh/nvkelso/natural-earth-vector@master/geojson/ne_110m_admin_0_countries.geojson" -o /usr/share/nginx/html/world.geojson \
   || curl -fsSL "https://raw.githubusercontent.com/nvkelso/natural-earth-vector/master/geojson/ne_110m_admin_0_countries.geojson" -o /usr/share/nginx/html/world.geojson \
   || echo "world.geojson yuklanmadi" ) ; true
EXPOSE 80
