# Overview

The MVP (Minimum Viable Product, or a game, in this case) will include a subset of the overall features and game capabilities. Its purpose is to provide initial direction in the development of core game functionality and to reach a point where player testing can yield useful feedback.

# Features

The game features to be included in the MVP are:
* Player guest accounts (these may be created manually and provided through a link).
* Total (global) population.
* Default production of basic necessities.
  * Effectively, unemployed individuals will randomly produce small amounts of products.
* Stocks of goods.
  * There is a global stock for every type of good that is being produced.
* Quality of goods.
  * Every good can be produced in some degree of quality, requiring more work or different requirements for higher quality.
* Population demand per good, which is driven by individuals purchasing goods from the stocks.
  * The population will require specific goods as necessities (defined in Producible Goods).
  * Individuals will have income from the jobs that they work or products that they sell during unemployment.
  * Income for each individual is split into the different categories and qualities of goods, based on tiers for the necessity of each type of good.
  * The goods of the population, in each category and quality, will be reduced as a total across ownership by the population.
  * The income for each category and quality is reduced in exchange for goods from stocks, which replenish the population's stockpiles.
  * Goods purchased from stocks are determined proportionately across available qualities based on the amount of income that can be spent on it.
* Average quality of life.
  * For the MVP, quality of life is a measurement of how much of the population is buying the goods that they need and want and the services that can help them.
  * This is calculated by how effectively the population is maintaining its ratio of necessities purchased (np) to necessities required (nr), multiplied by the ratio of overall quality across all purchased necessities (qnp) to the total maximum quality (qnt) achievable for those goods, as well as the ratio of luxuries purchased (lp) to luxuries desired (ld), which is multiplied by the ratio of overall quality across all luxury purchases (qlp) to the total maximum quality (qlt) achievable for those goods, as well as the ratio of service work completed (sc) to total service work desired (sd), which is multiplied by the ratio of overall quality across all service work performed (qsp) to the total maximum quality (qst) achievable for that service work. These ratios are calculated independently for every type of necessity, luxury and service work, with all necessity ratios (np/nr * qnp/qnt) being multiplied together, then added to all luxury ratios (lp/ld * qlp/qlt), that have been multiplied together, with that then added to all service work ratios (sc/sd * qsp/qst). The result is then divided by 3, to reduce the value to within the range of 0 to 1. Using the defined variables for the above, the equation is modeled as: ((np/nr * qnp/qnt) * (...) + (lp/ld * qlp/qlt) * (...) + (sc/sd * qsp/qst) * (...)) / 3.
* Average wellbeing.
  * For the MVP, wellbeing is a measurement of how much the population is able to buy the goods that they need, and at what quality.
  * This is a sub-calculation of the quality of life, effectively being the same but without considering luxuries in the equation, thus being (np/nr * qnp/qnt) * (...) of the previous equation.
* Population change.
  * The rate at which the population changes is based on the variance of wellbeing from the expected equilibrium point, which is 0.7.
    * Greater than 0.7 wellbeing results in a population increase, less than results in a population decrease.
  * If the wellbeing is greater than 0.95, then the quality of life is used to determine a higher rate of population increase.
* Player funds.
  * The player is granted an initial amount of money.
  * The player funds increase by any income that is leftover after any company expenses.
  * The player can spend their funds on any of their companies (to hire workers or buy things) or to start new companies.
* Player companies.
  * The player can start companies using their own funds.
  * The player can choose what good the company will make.
  * The player can choose, and change at any time, the quality of the goods being made.
* Goods production.
  * The player can choose a company that they will work at.
  * While working at a company, the company will produce its goods (if it has its required resources).
  * This is represented by a total number of goods in stock at the company.
* Hiring workers.
  * The player can hire workers to produce goods at a company, whether the player is currently working at that company or not.
  * Workers will work when required resources are available and the player has funds to pay them.
  * The player can set the rate at which workers are paid.
  * Workers are only available if there are unemployed members of the population.
  * Workers may leave for another company if the other company is willing to pay them much more.
* Transporting goods/resources.
  * Goods produced by a company must be transported to the global stock.
  * This can be done manually by the player (instead of producing things) or by assigned workers.
* Buying required resources.
  * The player must buy any resources required for production.
  * The player can choose the quality of the resource to be purchased which influences the quality of the goods produced by their company.
  * The player's funds are used to do so, for the company that is buying the resources.
  * The resources require transportation to be delivered to the company, which can be done by the player or an assigned worker.
* Providing services.
  * A company can also be in the services industry.
  * Services can be contracted as needed/desired, which will be done by other companies or the population.
  * A player of a goods company may contract a services company to handle transportation of their resources/goods.

# Producible Goods

[List the goods that can be produced in the MVP.]

# Providable Services

[List the services that can be provided in the MVP.]