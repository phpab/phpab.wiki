This page defines the terminology being used within phpab.

Let's agree on some key words. Luckily, we're 3, so majority wins. Please correct any grammar/spelling error you might find.

* **Test** is an AB Test. Shorter name for simplicity, despite it might collide with unit test.
* **Variant** is a version for every Test. Will it be provided in integers (0, 1, 2) or literals (A, B, C)? **Edit Patrick:** I am for VariantInterface::getIdentifier or something similar. So the user can choose how his namingstrategy is. We cannot rely on the array keys of cause, because Variants can be added to a running test (which i would not recommend, but it's possible)
* **Engine** (or Runner?) are the orchestrator class handling the **Test**s and their policies.
* **Configuration** is the object the **Runner** uses to be able to orchestrate.
* **Configurator** provides **Configuration** to orchestrator.
* **VariantChooser** assigns users a **Variant** depending on their own policy, but only if they passed the **ParticipationStategy**.
* **ParticipationStategy** filters the traffic each **Test** will provide a **Variant**.
* **Storage** is the user space memory where **Variant** for each Test is stored. Typical cases are Sessions and Cookies.
* **Analytics** is the web space memory where **Variant** for each test and user is stored. Typical case is Google Experiment.