FROM public.ecr.aws/awsguru/aws-lambda-adapter:1.1.0@sha256:17cfd08eff1dfea3f6a9a1e9c65fdac80aa4919b6085e746615530f43f57d2f1 AS adapter

FROM ghcr.io/octo-sts/webhook:0.15.0@sha256:bf514030ed1c0a51265db181495bcb45c8a5517a8e41beac5082ea37725bcbbd
COPY --from=adapter /lambda-adapter /opt/extensions/lambda-adapter
