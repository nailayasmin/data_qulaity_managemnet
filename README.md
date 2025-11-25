Multi-Interpreter QA/QC Analysis

Developer: Ms. Naila Yasmin – Remote Sensing & GIS Expert, FAO
Contact: Naila.Yasmin@fao.org

This package performs quality assessment and cross-interpreter analysis on labeled datasets, where multiple interpreters have annotated the same samples. It reshapes combined datasets so that each interpretation is separated by a unique identifier (id) and evaluates label consistency using metrics like Cohen’s Kappa (other metrics can also be tested).

Key Features

Overall Agreement Analysis: Calculates the overall agreement among interpreters.

Class-Level Agreement: Evaluates agreement per LULC and change classes.

Cross-Interpreter Confusion Analysis:

Identifies classes that are frequently confused.

Extracts the top confusion pairs per class (padded with NaN if fewer exist).

Highlights ambiguous class boundaries, inconsistent labeling, or unclear guidelines.

Purpose

Assess reliability of interpreter-assigned labels.

Detect high-confusion classes and potential data-quality issues.

Provide actionable insights to refine annotation protocols.
