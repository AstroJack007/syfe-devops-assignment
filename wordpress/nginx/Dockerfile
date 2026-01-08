FROM ubuntu:22.04

RUN apt update && apt install -y \
  build-essential \
  libpcre3 libpcre3-dev \
  zlib1g zlib1g-dev \
  libssl-dev \
  libpq-dev \
  wget

WORKDIR /opt

RUN wget https://github.com/vozlt/nginx-module-vts/archive/refs/tags/v0.2.2.tar.gz \
 && tar -xvf v0.2.2.tar.gz

RUN wget https://openresty.org/download/openresty-1.21.4.1.tar.gz \
 && tar -xvf openresty-1.21.4.1.tar.gz \
 && cd openresty-1.21.4.1 \
 && ./configure \
    --prefix=/opt/openresty \
    --with-pcre-jit \
    --with-ipv6 \
    --without-http_redis2_module \
    --with-http_iconv_module \
    --with-http_postgres_module \
    --with-http_stub_status_module \
    --add-module=/opt/nginx-module-vts-0.2.2 \
    -j8 \
 && make \
 && make install

RUN mkdir -p /var/log/nginx


CMD ["/opt/openresty/nginx/sbin/nginx", "-g", "daemon off;"]
