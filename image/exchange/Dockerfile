FROM public.ecr.aws/awsguru/aws-lambda-adapter:1.1.0@sha256:17cfd08eff1dfea3f6a9a1e9c65fdac80aa4919b6085e746615530f43f57d2f1 AS adapter

FROM ghcr.io/octo-sts/app:0.15.0@sha256:e44cd6a59b232afff833f824b89c5d7b5d8b5208317d1f28c7c324bc7ba1c7b1
COPY --from=adapter /lambda-adapter /opt/extensions/lambda-adapter
