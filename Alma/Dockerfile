#docker build -t alma9root64004 .
#docker tag alma9root64004:latest kamilskwarczynski/nukamil:alma9root64004
#docker push kamilskwarczynski/nukamil:alma9root64004

########################################
# Stage 0: Build dependencies (devel packages, NOT shipped)
########################################
FROM almalinux:9 AS build-deps

RUN dnf -y install --setopt=install_weak_deps=False --nodocs epel-release && \
    dnf -y --enablerepo=crb install --setopt=install_weak_deps=False --nodocs \
        wget git gl2ps gl2ps-devel \
        gcc gcc-c++ gcc-gfortran \
        make cmake openssl-devel \
        perl giflib-devel xrootd-devel xrootd-client-devel \
        which findutils procps-ng libSM-devel libICE-devel \
        ncurses ncurses-devel libuuid-devel \
        tar gzip xz unzip krb5-devel fontconfig-devel \
        python3.12 python3.12-devel python3.12-pip python3.12-numpy \
        libarrow-devel \
        openssh-clients fftw-devel gsl-devel gmp-devel hdf5-devel cfitsio-devel graphviz-devel \
        libX11-devel libXpm-devel libXft-devel libXext-devel libXt-devel libXaw-devel \
        mesa-libGLU-devel glew-devel motif-devel \
        libpng-devel libjpeg-turbo-devel freetype-devel \
        sqlite-devel libxml2-devel davix-devel \
        lz4-devel zlib-devel xz-devel pcre-devel \
        tbb-devel protobuf-devel protobuf-compiler && \
    dnf clean all && rm -rf /var/cache/dnf

########################################
# Stage 1: Build ROOT against Python 3.12
########################################
FROM build-deps AS root-builder

ARG ROOT_VERSION=v6-40-04
ARG NCORES=16

RUN git clone --depth 1 --branch ${ROOT_VERSION} \
        https://github.com/root-project/root.git /tmp/root-src && \
    mkdir /tmp/root-build

WORKDIR /tmp/root-build

RUN cmake /tmp/root-src \
        -DCMAKE_INSTALL_PREFIX=/opt/root/${ROOT_VERSION} \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_CXX_STANDARD=17 \
        -Dminuit2_omp=OFF \
        -Darrow=ON \
        -Dmathmore=ON \
        -Dclad=OFF \
        -Dbuiltin_zstd=ON \
        -Droot7=OFF \
        -DPython3_EXECUTABLE=/usr/bin/python3.12 && \
    make -j${NCORES} && make install

# Slim the install: drop tutorials, strip symbols
RUN rm -rf /opt/root/${ROOT_VERSION}/tutorials && \
    find /opt/root/${ROOT_VERSION} -type f \
        \( -name '*.so' -o -name '*.so.*' -o -path '*/bin/*' \) \
        -exec strip --strip-unneeded {} + 2>/dev/null || true

########################################
# Stage 2: Final runtime image
########################################
FROM almalinux:9 AS final

ARG ROOT_VERSION=v6-40-04
# Python packages from pip
ARG PIP_PACKAGES="pyyaml matplotlib pyarrow"
# NOTE: xrootd is intentionally NOT installed here. EPEL now only ships 6.x
# (different sonames); ROOT was linked against 5.9.9, so we copy those libs
# from the build-deps stage below.
RUN dnf -y install --setopt=install_weak_deps=False --nodocs dnf-plugins-core epel-release && \
    dnf config-manager --set-enabled crb && \
    dnf -y install --setopt=install_weak_deps=False --nodocs \
        `# toolchain` \
        cmake gcc gcc-c++ gcc-gfortran gdb git make perl pkgconf-pkg-config protobuf-compiler wget \
        `# shell utilities` \
        bash-completion findutils gzip less nano openssh-clients procps-ng tar tmux unzip vim-minimal which \
        `# python` \
        python3.12 python3.12-devel python3.12-numpy python3.12-pip \
        `# math / science` \
        cfitsio fftw-devel gmp gmp-devel graphviz gsl-devel hdf5-devel libarrow-devel libomp-devel tbb tbb-devel \
        `# compression / crypto / network / grid` \
        curl-devel davix-devel krb5-devel lz4-devel openssl-devel xz-devel zlib-devel \
        `# core libs` \
        libxml2 libxml2-devel ncurses ncurses-devel libuuid-devel pcre pcre-devel protobuf protobuf-devel sqlite-devel \
        `# graphics / fonts / X11` \
        fontconfig fontconfig-devel freetype freetype-devel giflib giflib-devel gl2ps gl2ps-devel glew glew-devel \
        libglvnd-opengl libICE libICE-devel libjpeg-turbo libjpeg-turbo-devel libpng libpng-devel libSM libSM-devel \
        libX11 libX11-devel libXaw libXaw-devel libXext libXext-devel libXft libXft-devel libXpm libXpm-devel libXt libXt-devel \
        mesa-libGLU mesa-libGLU-devel motif motif-devel && \
    python3.12 -m pip install --no-cache-dir ${PIP_PACKAGES} && \
    ln -sf /usr/bin/python3.12 /usr/local/bin/python3 && \
    ln -sf /usr/bin/python3.12 /usr/local/bin/python && \
    ln -sf /usr/bin/pip3.12   /usr/local/bin/pip3 && \
    ln -sf /usr/bin/pip3.12   /usr/local/bin/pip && \
    dnf clean all && rm -rf /var/cache/dnf /root/.cache

# copy ROOT
COPY --from=root-builder /opt/root/${ROOT_VERSION} /opt/root/${ROOT_VERSION}

# xrootd 5.9.x libs (soname .so.3) that ROOT's libNetxNG was linked against,
# plus the libs xrootd itself depends on
COPY --from=build-deps /usr/lib64/libXrd*.so* /usr/lib64/
COPY --from=build-deps /usr/lib64/libisal.so* /usr/lib64/
COPY --from=build-deps /usr/lib64/libtinyxml.so* /usr/lib64/
RUN ldconfig
RUN ldconfig

# environment
ENV SHELL=/bin/bash
ENV ROOTSYS=/opt/root/${ROOT_VERSION}
ENV PATH=/opt/root/${ROOT_VERSION}/bin:${PATH}
ENV LD_LIBRARY_PATH=/opt/root/${ROOT_VERSION}/lib:/opt/root/${ROOT_VERSION}/lib/root:/usr/lib64
ENV PYTHONPATH=/opt/root/${ROOT_VERSION}/lib/root:/opt/root/${ROOT_VERSION}/lib

SHELL ["/bin/bash", "-c"]

# interactive shells get the ROOT environment automatically
RUN echo '[ -f /usr/share/bash-completion/bash_completion ] && source /usr/share/bash-completion/bash_completion' >> /etc/bashrc && \
    echo "source ${ROOTSYS}/bin/thisroot.sh" >> /etc/bashrc

# verify toolchain and catch any missing runtime libs
RUN source ${ROOTSYS}/bin/thisroot.sh && \
    root-config --version && \
    python3 --version && \
    pip --version && \
    python3 -c "import ROOT; print(ROOT.gROOT.GetVersion())" && \
    ( for f in $(find ${ROOTSYS}/lib -name '*.so*'); do \
          ldd "$f" 2>/dev/null | grep "not found" | sed "s|^|MISSING in $f:|"; \
      done | tee /tmp/missing.txt; \
      test ! -s /tmp/missing.txt ) && \
    rm -f /tmp/missing.txt

CMD ["/bin/bash"]
