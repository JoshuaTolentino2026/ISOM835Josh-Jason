# ISOM835Josh-Jason
Final Project for ISOM 835, a model that predicts online shopping behaviour
**ISOM 835 | Final Project:** Memo
**TO:** E-Commerce Marketing Manager
**FROM:** Joshua Tolentino and Jason Yany
**DATE:** December 14, 2026
**SUBJECT:** Using a Predictive Model to Increase Online Purchases and Reduce Unnecessary Discounts

**The Business Question**

Online retailers face a challenge when deciding which customers should receive promotional discounts. Offering discounts to every visitor may encourage additional purchases, but it also reduces profit margins when customers would have purchased without an incentive. On the other hand, failing to offer discounts to hesitant shoppers may result in lost sales.

Currently, the retailer provides similar discount pop-ups and chat prompts to all website visitors. Our goal is to improve this approach by identifying customers who may benefit from a limited-time 5% discount while preserving revenue from customers who are already likely to purchase.
The Predictive Model

Our team developed a predictive model using the University of California, Irvine (UCI) Online Shoppers Purchasing Intention dataset. The dataset contains 12,330 browsing sessions collected over one year, including information about pages visited, time spent browsing, exit rates, bounce rates, and visitor characteristics. We initially tested a logistic regression model before developing a more advanced Gradient Boosted Model.


**What the Model Predicts**

Our final model achieved an Area Under the Curve (AUC) score of 0.929, compared with 0.8866 for our baseline logistic regression model.
The Recommended Decision

We recommend that the e-commerce marketing manager use the model to identify hesitant shoppers who may respond to a targeted 5% discount. Rather than automatically displaying discounts to every visitor, the retailer should prioritize customers whose predicted purchase probabilities fall within a middle-risk category.


**The Dollars: Financial Impact**

The primary financial benefit of our model comes from increasing conversions among hesitant shoppers while reducing unnecessary discounts to customers who would have purchased at full price. Eliminating unnecessary discounts would preserve revenues from consumers who would have made a purchase regardless, before accounting for any changes in customer behavior or implementation costs. Additional financial benefits could come from converting hesitant visitors who otherwise would have left without purchasing.


**The Trust Story: Why We Believe the Model**

Our model demonstrates strong predictive performance, with a final HistGradientBoosting model achieving an AUC of 0.929, demonstrating an improvement over the baseline logistic regression model. Using a SHAP analysis to examine which variables influenced individual predictions, PageValues consistently emerged as the strongest predictor, while ExitRates, Month, and VisitorType provided additional information. These findings help explain why the model assigns different purchase probabilities to different visitors.


**Recognizing limitations**

Our analysis identified two important limitations. First, the model performs less reliably for visitors with limited browsing activity because there is less behavioral information available. Second, purchasing behavior changes throughout the year. Holiday shopping patterns in November and December may differ substantially from those during spring and summer. The model should therefore be monitored and periodically updated as customer behavior changes.


**Final Recommendation**

Our analysis demonstrates that predictive analytics can help retailers better understand customer purchasing behavior and make more informed promotional decisions.

With an AUC of 0.929, our model provides a strong foundation for identifying likely purchasers and potentially hesitant shoppers.


We recommend that the e-commerce marketing manager take three steps:

**1.**	Launch a pilot program offering targeted 5% discounts to selected visitors.

**2.**	Measure financial performance by comparing incremental purchases and costs

**3.**	Expand the strategy if the pilot demonstrates a measurable improvement


**Bottom Line**

Our predictive model offers the retailer an opportunity to move away from blanket discounting toward a more targeted promotional strategy. By identifying purchasing patterns and testing discounts where they are most likely to influence behavior, the retailer can potentially increase conversions while protecting profit margins.

