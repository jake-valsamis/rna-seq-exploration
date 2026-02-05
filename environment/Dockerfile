# hash:sha256:69ef50ccd197744e2aebeabba868e8074061bb366533024e2b80f24007e14868
ARG REGISTRY_HOST
FROM $REGISTRY_HOST/codeocean/jupyterlab:3.6.1-miniconda4.12.0-python3.9-ubuntu20.04

ARG DEBIAN_FRONTEND=noninteractive
ARG GIT_ASKPASS
COPY git-askpass /

RUN pip install -U --no-cache-dir \
    matplotlib==3.9.4 \
    pandas==2.3.3 \
    scikit-learn==1.6.1 \
    seaborn==0.13.2
