# Contributing to Energy Market Intelligence

This is a student-built Python and SQL project for reproducible energy analytics and forecasting. Feedback on data quality, forecast evaluation, and dashboard usability is welcome.

## Try the project before opening an issue

Follow the [local setup instructions](README.md#run-locally). The first pipeline run downloads public Our World in Data energy records (internet access is required). A changing upstream dataset may produce different record counts or forecast values from the documented example.

## Useful first contributions

- Document a reproducibility problem, including your Python version, operating system, and command.
- Add a small synthetic-data test for missing years, duplicate records, or derived indicators.
- Suggest a better chronological validation experiment, ensuring that future information cannot leak into training.
- Improve dashboard accessibility, chart labels, or source documentation.

## Submitting a change

1. Open a focused issue or check whether one already exists. Include the expected behavior, actual behavior, relevant commands, and a minimal reproducer.
2. Create a branch in your fork. Keep unrelated changes separate.
3. Run `python -m pytest` from the repository root. For pipeline or dashboard changes, also run the commands in the README; include the results and any limitations in the pull request.
4. Reference data sources and preserve their attribution. Do not commit credentials, `.env` files, downloaded datasets, or generated exports.

Contributions to the code use the repository's [MIT License](LICENSE). Data remains subject to its upstream terms. Please do not use model predictions as financial or investment advice.
