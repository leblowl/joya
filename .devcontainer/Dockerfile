# https://hub.docker.com/layers/library/openjdk/25-trixie/images/sha256-89043ef7364eb381b776509c9ac1f514edfb1f7d8d796ddf111e2464b831a6ee
FROM openjdk:25-trixie@sha256:402a9a38443a191c7843719162776c44144cb8d8b799038aa92eca7de4d7975a

RUN apt-get update && apt-get install -y \
    curl

# Install Gradle
#
# ENV GRADLE_HOME=/opt/gradle
# ENV PATH="${GRADLE_HOME}/bin:${PATH}"

# RUN set -eux; \
#     BASE_URL="https://services.gradle.org/distributions"; \
#     ZIP="gradle-9.1.0-bin.zip"; \
#     curl -fsSLO "${BASE_URL}/${ZIP}"; \
#     curl -fsSLO "${BASE_URL}/${ZIP}.sha256"; \
#     \
#     # Verify checksum
#     echo "$(cat ${ZIP}.sha256)  ${ZIP}" | sha256sum -c -; \
#     \
#     # Install Gradle
#     unzip -q "${ZIP}" -d /opt; \
#     mv "/opt/gradle-9.1.0" "${GRADLE_HOME}"; \
#     \
#     # Cleanup
#     rm -f "${ZIP}" "${ZIP}.sha256"

RUN echo "alias gw='./gradlew'" >> ~/.bashrc

WORKDIR /app
