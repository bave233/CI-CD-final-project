# ci-cd-final-project

[![CI workflow](https://github.com/bave233/ci-cd-final-project/actions/workflows/workflow.yml/badge.svg)](https://github.com/bave233/ci-cd-final-project/actions/workflows/workflow.yml)

Final project for the IBM course **CI/CD Tools and Practices**: a CI/CD pipeline
for a Hit Counter REST service written in Python and Flask.

- **CI**, GitHub Actions: [`workflow.yml`](.github/workflows/workflow.yml) lints the
  code with flake8 and runs the unit tests with nose.
- **CD**, OpenShift Pipelines (Tekton): `cleanup -> git-clone -> flake8 -> nose -> buildah -> deploy`

| File | Purpose |
| --- | --- |
| [`.tekton/tasks.yml`](.tekton/tasks.yml) | `cleanup` and `nose` tasks |
| [`.tekton/pvc.yml`](.tekton/pvc.yml) | `oc-lab-pvc`, the pipeline's workspace |
| [`.tekton/pipeline.yml`](.tekton/pipeline.yml) | The pipeline |
| [`.tekton/pipelinerun.yml`](.tekton/pipelinerun.yml) | Starts a run |

## Run the tests locally

Requires Python 3.9.

```bash
pip install -r requirements.txt
flake8 service --count --max-complexity=10 --max-line-length=127 --statistics
nosetests
```

## Deploy to OpenShift

```bash
oc apply -f .tekton/tasks.yml -f .tekton/pvc.yml -f .tekton/pipeline.yml
oc create -f .tekton/pipelinerun.yml
```

When the run has succeeded:

```bash
oc logs deployment/hitcounter
```

## Credits and license

Based on the [IBM Skills Network template](https://github.com/ibm-developer-skills-network/vselh-ci-cd-final-project-template).
Licensed under the Apache License 2.0. See [LICENSE](LICENSE).
