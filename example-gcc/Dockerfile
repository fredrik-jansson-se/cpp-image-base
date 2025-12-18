# vi: ft=dockerfile
FROM ghcr.io/fredrik-jansson-se/cpp-image-base:main AS code
ARG TARGETPLATFORM
WORKDIR /src
COPY test.cpp .

RUN <<EOF
g++ -std=c++17 -O3 -o test \
  $(pkg-config openssl --cflags) \
  $(pkg-config nlohmann_json --cflags) \
  test.cpp \
  $(pkg-config openssl --libs) \
  -L "/opt/$TARGETPLATFORM/lib" \
  -l :libboost_thread.a
EOF

FROM gcr.io/distroless/cc-debian13
ARG TARGETPLATFORM

COPY --from=code /src/test /usr/local/bin/.
CMD ["/usr/local/bin/test"]
