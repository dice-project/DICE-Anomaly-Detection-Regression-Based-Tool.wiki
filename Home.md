# Introduction
Every new code commit might potentially introduce changes resulting in the performance degradation and anomalous behaviour of the application under development. Regression-Based Anomaly Detection Tool (RBADT) aims to help software developers to flag potential anomalies at every new code deployment.


# Architecture
The high-level architecture of the tool is shown on the Figure below:

![](http://wp.doc.ic.ac.uk/dice-h2020/wp-content/uploads/sites/75/2016/08/Figure_1-e1472638202945.png)

where

* **Model training** module creates a statistical performance model of an application (for the performance metric defined by the developer) at the latest deployment.
* **Model analysis** module compares the model trained on the previous step to the model trained at the previous deployment (or any other of the previous deployments if the developer specifies the deployment version in advance). Model analysis procedure also supports comparison of two previously created models. In this case it would simply retrieve both models from the model repository foregoing model training step.

For more information on the architecture, functionality algorithms employed in the tool please refer to the DICE [deliverable D4.3](http://wp.doc.ic.ac.uk/dice-h2020/wp-content/uploads/sites/75/2016/08/D4.3-Quality-anomaly-detection-and-trace-checking-tools-Initial-version.pdf) and user manual found on the main page of this repository.


# Contact
If you notice a bug, want to request a feature, or have a question or feedback, please send an email to the tool maintainer:

Tatiana Ustinova, Imperial College London, t.ustinova@imperial.ac.uk