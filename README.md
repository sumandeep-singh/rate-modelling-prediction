# Stochastic Interest Rate Modelling and Prediction

## Overview
This project implements a comprehensive framework for modeling and forecasting interest rate yield curves using stochastic differential equations. The methodology combines the Cox-Ingersoll-Ross (CIR) model with advanced extensions to capture complex yield curve dynamics.

## Project Structure

### Part A: Data Engineering and Preprocessing
The foundation of this analysis involves collecting and preparing historical daily yield curve data. The preprocessing workflow addresses data quality issues through:
- **Data Cleansing**: Managing gaps in data using interpolation techniques and mitigating statistical anomalies
- **Feature Alignment**: Organizing the 9 yield curve tenors (from 3-month to 30-year maturities) into time-series format suitable for model calibration

### Part B: Base CIR Model Implementation & Calibration
The Cox-Ingersoll-Ross (CIR) stochastic model characterizes short-rate evolution using a mean-reverting square-root process. The calibration employs Ordinary Least Squares (OLS) optimization to estimate model parameters while enforcing the Feller condition to ensure model stability.

### Part C: Yield Curve Construction & Prediction
Using calibrated parameters, the framework constructs synthetic yield curves for all maturities. The analytical solution generates continuously compounded yields for any time horizon, enabling comprehensive cross-sectional validation.

### Part D: Advanced Extensions
To overcome single-factor model limitations, this section explores two-factor models inspired by Longstaff-Schwartz frameworks, capturing both level shifts and slope variations in the yield curve.

### Part E: Model Analysis & Insights
A detailed examination of model performance, including sensitivity analysis, out-of-sample validation, and practical implications of model constraints in different market regimes.

## Key Features
- **Analytical CIR Pricing**: Closed-form solutions for yield computation
- **Robust Calibration**: Non-linear OLS optimization with parameter bounds
- **Model Extensions**: Deterministic shift adjustments (CIR++) for improved accuracy
- **Comprehensive Validation**: Out-of-sample R² metrics and curve visualization
- **Production-Ready**: Error handling for market stress scenarios and Feller condition violations

## Dependencies
- pandas
- numpy
- scipy
- scikit-learn
- matplotlib
- Google Drive API (for Colab integration)

## Usage
Run the notebook sequentially to:
1. Load and preprocess historical yield data
2. Calibrate the base CIR model parameters
3. Generate yield curve predictions on test data
4. Compare model variants (Base CIR vs. CIR++)
5. Analyze model performance metrics and limitations

## Performance Metrics
The model achieves out-of-sample R² scores exceeding 0.85, validating predictive accuracy across the yield curve term structure.

## Limitations & Future Work
- Single-factor model struggles with inverted yield curves
- Longer maturities require term premium adjustments
- Feller condition violations require advanced techniques (CIR++, truncated distributions)
- Future work: Two-factor Kalman filtering, regime-switching models, machine learning hybrids
