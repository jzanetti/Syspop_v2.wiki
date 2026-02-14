The generation process is broken down into 5 core steps:

**1. Data Ingestion from Aggregated Data**

First, the package ingests aggregate data tables containing various demographic characteristics from official government statistics. These datasets can be provided locally or queried directly through an API.

The tables capture different intersections of data. For example:

* Dataset A might contain population counts by gender and age.
* Dataset B might detail gender and occupation.

The package relies on linking these datasets together through their shared attributes. If Dataset A connects to Dataset B via "Gender," and Dataset B connects to Dataset C via "Occupation," then Datasets A and C become indirectly connected through a chain of dependencies. This interconnected data structure is essential for generating a synthetic population using this package.

**2. Sequential Modeling (Chaining)**

The attributes for the synthetic individuals are not generated all at once. Instead, they are generated sequentially. Previously generated attributes become the input features for the next step.

For example, to predict an individual's occupation, the model uses their age, gender, and location from the current step, combined with the previously generated industry as predictor features.

**3. Machine Learning with XGBoost**

The core methodology relies on training an XGBClassifier to learn the probability distributions of demographic combinations.

Model Type: The code uses XGBoost with native categorical support (enable_categorical=True and tree_method="hist").

Objective Function: It uses the multi:softprob objective. This means the model is trained to output the probability of an individual belonging to every possible target class combination, rather than just making a single deterministic prediction.

**4. Probabilistic Sampling (Allocation)**

Once the model is trained on the aggregate distributions, it makes predictions on the base population to generate specific unit records.

Instead of simply assigning the most likely attribute to a synthetic person, the script calculates the predicted probabilities for all possible outcomes for that individual. It then uses a vectorized sampling approach (e.g., np.random.choice based on the predicted probability array) to randomly select an outcome for each row.

This probabilistic approach ensures that the generated population accurately represents the statistical variance and distributions of the original census data.

**5. Post-Processing and Output**

After the predictions and sampling are completed for a given feature (such as income), different demographic features can be further processed when needed (for example, averaging values over specific demographic groups).

Finally, the fully attributed base population is cast as a categorical dataset, ready for use in downstream simulations and analyses.