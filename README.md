[![GitHub Actions](https://github.com/dcycle/docker-yaml-lint/actions/workflows/config.yml/badge.svg)](../../actions/workflows/config.yml)

Lint Yaml files with [yamllint](https://github.com/adrienverge/yamllint).

For example, for a single file:

    docker run --rm -v $(pwd)/examples:/app/code dcycle/yaml-lint:3 -s code/yaml.yaml

For example, with all files in a project:

    find . -name "*.yml" -not -path "*drupal/config*" -print0 | \
      tr '\n' '\0' | \
      xargs -0 -I '$' docker run --rm \
      -v "$(pwd)":/app/code dcycle/yaml-lint:3 -s "code/$"

See [this project on the Docker Hub](https://hub.docker.com/r/dcycle/yaml-lint/).

This is a random string to trigger rebuilding: D3719779-9F3C-4850-AE35-FC67E39B4C5B
