CICD Pipeline

![CICD Pipeline](https://github.com/StudyConnect-ZHAW/StudyConnect/blob/3c899c579afd15d0845ddb8ebd6d6d339227d360/image/deployment-view/cicd.svg)

In der CICD Pipeline verwenden wir ArgoCD um die Versionen der Packages von GHCR.IO auf Rancher zu veröffentlichen.

Aktuell ist folgender Ablauf definiert:

1. Pull request wird akzeptiert und in Main merged
2. Workflow trigger
> 1. Version bump basierend auf PR tag
> > 1. Major -> x.0.0 + 1.0.0
> > 2. Minor -> x.x.0 + 0.1.0
> > 3. Patch -> x.x.x + 0.0.1
> 2. Package wird mit neuer Version auf ghcr.io hochgeladen
> 3. Push auf deployment Repository mit neuer Package Versionsnummer
3. ArgoCD prüft Änderungen in deployment Repository
4. ArgoCD nimmt neues Package und managed release auf Rancher