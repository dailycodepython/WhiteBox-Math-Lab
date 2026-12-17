# 🔬 White-Box Math Lab

Physics-informed data analysis without black boxes. Exploring Random Matrix Theory, Spectral Graph Theory, Hodge Decomposition, Koopman Operators, and Information Geometry.


**Math Over Brute Compute: Spectral, Geometric & Conformal Methods for Complex Systems**

[![Book Release](https://img.shields.io/github/v/release/dailycodepython/WhiteBox-Math-Lab?label=Book%20Release&color=blue)](https://github.com/dailycodepython/WhiteBox-Math-Lab/releases/latest)
[![PDF Downloads](https://img.shields.io/github/downloads/dailycodepython/WhiteBox-Math-Lab/total?label=PDF%20Downloads&color=brightgreen)](https://github.com/dailycodepython/WhiteBox-Math-Lab/releases/latest)
[![Language](https://img.shields.io/badge/Book%20Language-Russian%20(RU)-orange)](#)
[![Python](https://img.shields.io/badge/Python-3.10%2B%20%7C%20NumPy-3776AB?logo=python&logoColor=white)](#)


---

## 📘 Книга: «Математика против грубой силы» (PDF, RU)
*Спектральные, геометрические и конформные методы анализа сложных систем (Санкт-Петербург, 2026)*

> **Философия проекта:** Вместо обучения непрозрачных нейросетей на тысячах зашумленных признаков мы сжимаем динамику сложной системы до шести фундаментальных геометрических, спектральных и топологических инвариантов. Каждый метод сопровождается строгой математической постановкой, блоком «Физическая интуиция» и эталонным кодом на чистом `NumPy` с синтетическими стресс-тестами.

👉 **[Скачать PDF-версию книги (v1.0-book-ru)](https://github.com/dailycodepython/WhiteBox-Math-Lab/releases/download/v1.0-book-ru/whitebox_math_book_PRINT_A4_sig16.pdf)** *(или перейти на [страницу релиза](https://github.com/dailycodepython/WhiteBox-Math-Lab/releases/tag/v1.0-book-ru))*



### Оглавление и структура методов

| Глава | Тема и математический аппарат | Ключевые инварианты и алгоритмы |
| :--- | :--- | :--- |
| **Глава 1** | **Теория случайных матриц (RMT)** | Закон Марченко–Пастура, край Трейси–Уидома, резольвента Стилтьеса (RIE), $\text{IPR}(v_i)$, $\Delta\text{AR}$ |
| **Глава 2** | **Спектральная теория графов** | Дискретное внешнее исчисление (DEC), 1-лапласиан $L_1$, разложение Гельмгольца–Ходжа ($f_{\text{grad}}, f_{\text{curl}}, h$) |
| **Глава 3** | **Оператор Купмана и DMD** | Линеаризация в пространстве наблюдаемых, алгоритм Exact DMD, спектр устойчивости $\max \Re(\omega_j)$ |
| **Глава 4** | **Информационная геометрия** | Метрика Фишера–Рао $g_{ij}(\theta)$, геометрия Пуанкаре, скорость Фишера $v_{\text{Fisher}}$, дивергенции Брэгмана |
| **Глава 5** | **Тензорные сети (MPS / TT)** | Преодоление проклятия размерности, алгоритм TT-SVD, энтропия запутанности фон Неймана $S_{\text{vN}}$ |
| **Глава 6** | **Конформное предсказание** | Split Conformal Prediction, адаптивный конформный вывод (ACI) при дрейфе распределений |
| **Глава 7** | **Единая геометрия режимов** | Синтез шести инвариантов $z_t \in \mathbb{R}^6$, расстояние Махаланобиса и конформный детектор сдвигов $D_{\text{regime}}(t)$ |

---

## 💻 Reference Implementations & Labs


> **Philosophy:** *Math over brute compute.* Exploring transparent, physics-informed, and geometric methods for complex data analysis — strictly without black-box neural networks or gradient boosting.

---

### Core Thesis
Modern machine learning relies heavily on high-parameter black boxes that trade interpretability and stability for raw compute. This repository serves as an open research log exploring an alternative paradigm: **uncovering the underlying geometry, symmetries, and field equations of data** using pure linear algebra, statistical physics, and differential topology.

Every module in this lab follows a strict **white-box pipeline**:
1. **Analytical Foundations:** Deriving exact operators, invariants, and boundary conditions.
2. **Synthetic Stress-Testing:** Validating behavior on controlled manifolds with known ground truth.
3. **Real-World Validation:** Applying the mathematical core to high-dimensional financial, transactional, or dynamic systems.

---

### Research Roadmap & Modules

| # | Module | Mathematical Core | Primary Objective | Status |
| :--- | :--- | :--- | :--- | :--- |
| **01** | **[Random Matrix Theory](./01_random_matrix_theory)** | Marchenko–Pastur Law, Tracy–Widom Edge, Stieltjes Resolvent (RIE), IPR, Absorption Ratio ($\Delta\text{AR}$) | Separating true systemic structure from finite-sample noise and detecting early-stage market turbulence. | **Completed** |
| **02** | **[Spectral Graphs & Hodge Theory](./module_02_spectral_hodge)** | Graph Laplacians ($L_0, L_1$), Discrete Exterior Calculus (DEC), Helmholtz–Hodge Decomposition | Decomposing directed network flows into gradient hierarchies (leaders vs. followers), local curls, and harmonic cycles. | **Completed** |
| **03** | **[Koopman Operator & DMD](./module_03_koopman_dmd)** | Spectral Theory of Dynamical Systems, Dynamic Mode Decomposition | Linearizing nonlinear time-series evolution into pure oscillating and decaying physical modes. | **Completed** |
| **04** | **[Information Geometry](./module_04_information_geometry)** | Riemannian Statistical Manifolds, Fisher Information Metric, Bregman Divergences | Detecting regime shifts and phase transitions via geodesic distances on probability spaces. | **Completed** |
|**05** | **[Tensor Networks (MPS / TT)](./05_tensor_networks)** | Matrix Product States, TT-SVD, TT-Cross, Von Neumann Entropy | Capturing high-order nonlinear interactions and mapping cross-sector risk transmission without the curse of dimensionality. | **Completed** |
| **06** | **[Conformal Prediction](./06_conformal_prediction)** | Exchangeability, Non-Conformity Quantiles, Adaptive Conformal Inference (ACI) | Wrapping geometric models with distribution-free, mathematically guaranteed uncertainty bounds. | **Completed** |
| **07** | [**Unified Regime Geometry**](./total_model_07_regime_geometry) | RMT + Hodge + Koopman + Fisher–Rao ($v_{\text{Fisher}}$) + TT-SVD ($S_{\text{vN}}$) + ACI | Integrating all 6 geometric & topological invariants into a unified market regime detector and conformal risk engine (validated on S&P 500, $N=45$). | **Completed** |


---

### Tech Stack
* **Core Compute:** `NumPy`, `SciPy`, `JAX` (pure linear algebra & spectral solvers)
* **Verification:** Synthetic manifold generators & real-world empirical benchmarks
* **No Black Boxes:** Zero deep learning frameworks, zero tree-based ensembles.
