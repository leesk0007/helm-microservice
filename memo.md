```bash
# chart를 압축해서 docs/ 폴더 안에 저장하기
helm package . -d docs/
# index.yaml 파일을 docs/ 폴더 안에 자동 생성하기
helm repo index docs --url https://leesk0007.github.io/helm-microservice/
# 저장소에 어떤 chart가 들어있는지 검색
helm search repo msa
# 모든 저장소 동기화
helm repo update

helm install msa-release msa/msa-platform -n msa --create-namespace
```