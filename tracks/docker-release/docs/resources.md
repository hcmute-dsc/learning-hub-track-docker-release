## Ôn lại

- Track [Docker và Compose cơ bản](https://learn.hcmute-dsc.io.vn/tracks/docker-basics): image, tag, GHCR, Compose.
- Track [Docker nâng cao](https://learn.hcmute-dsc.io.vn/tracks/docker-intermediate): Buildx, builder, multi-stage, Trivy. Track này xây tiếp trên đó.

## Chương 1: Phát hành và phân phối image

- [Multi-platform builds](https://docs.docker.com/build/building/multi-platform/): build một image cho nhiều CPU, giả lập và cross-compile ([chương 1](../modules/01-release-images/lessons/02-multi-platform.md)).
- [Build drivers](https://docs.docker.com/build/builders/drivers/) và [containerd image store](https://docs.docker.com/desktop/features/containerd/): chuẩn bị builder build được nhiều nền tảng (chương 1).
- [docker buildx imagetools](https://docs.docker.com/reference/cli/docker/buildx/imagetools/): đọc và chép image index trên registry (chương 1).
- [Docker Hub: personal access tokens](https://docs.docker.com/security/access-tokens/), [Usage and limits](https://docs.docker.com/docker-hub/usage/) và [Trusted content](https://docs.docker.com/docker-hub/image-library/trusted-content/): token, rate limit, Official Image và Verified Publisher (chương 1).

## Chương 2: Bên trong Docker và orchestration

- [Docker Engine API](https://docs.docker.com/reference/api/engine/) và [Protect the Docker daemon socket](https://docs.docker.com/engine/security/protect-access/): API của daemon và vì sao phải giữ socket cẩn thận ([chương 2](../modules/02-under-the-hood/lessons/01-engine-api.md)).
- [Swarm mode overview](https://docs.docker.com/engine/swarm/) và [Kubernetes: Overview](https://kubernetes.io/docs/concepts/overview/): orchestration, đọc thêm sau [chương 2](../modules/02-under-the-hood/lessons/02-orchestration.md).
- [dockersamples/example-voting-app](https://github.com/dockersamples/example-voting-app): ứng dụng mẫu năm service của Docker, có sẵn file cho Compose, Swarm và Kubernetes (chương 2).

## Image dùng trong track

- [golang](https://hub.docker.com/_/golang), [alpine](https://hub.docker.com/_/alpine), [tonistiigi/binfmt](https://hub.docker.com/r/tonistiigi/binfmt).

## Học tiếp

- Build image trong CI với cache: [Cache khi build trong GitHub Actions](https://docs.docker.com/build/ci/github-actions/cache/) (`cache-from: type=gha`).
