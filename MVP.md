# Overview

The MVP (Minimum Viable Product, or a Minimally Playable Game, in this case) will include a subset of the overall features and game capabilities. Its purpose is to provide initial direction in the development of core game functionality and to reach a point where player testing can yield useful feedback.

# Features

The game features to be included in the MVP are:
* Player guest accounts (these may be created manually or provided through a link) for the one server/season that is running the MVP.
* Simulated worker population.
  * The number of non-player individuals that can be employed by player companies and whose income, needs, and desires determine the majority of the simulated demand.
* Player population.
  * The current number of players.
* Total (global) population.
  * Defined by the current number of players and non-player individuals.
* Default production of basic necessities.
  * Effectively, unemployed simulated workers will randomly produce small amounts of products.
  * This unorganized production should maintain a wellbeing (defined below) that is generally below the stable population point, although it should be stable at a specific reasonable pre-organized population. Effectively, without any players (or with players making poor decisions), the population should be slowly decreasing after the game starts, but one that will eventually reach a stable point.
* Stockpiles of goods.
  * There is a global stockpile for every type of good that is being produced.
* Goods expiration.
  * Some goods (e.g., certain foods) have an expiration, they will be removed from the stockpiles once they have expired, without the producing company receiving any payment.
* Goods Durability
  * Some goods have a durability measurement; in that they will be destroyed after being used so many times, thus requiring replenishment (new purchases).
  * For such goods purchased by the population, the durability is replaced by a long expiration time.
* Quality of goods.
  * Every good can be produced in some degree of quality, requiring more work or different requirements for higher quality.
  * Quality determines desirability for those that can afford it.
  * Quality can also equate to greater durability for some goods.
* Population demand per good, which is driven by individuals purchasing goods from the stockpiles.
  * The population will require specific goods as necessities (defined in Producible Goods).
  * Individuals will have income from the jobs that they work or products that they sell during unemployment.
    * This income, for players, is the total income from their companies.
  * Income for each individual is split into the different categories and qualities of goods, based on tiers for the necessity of each type of good, which itself varies based on how much income each individual has.
  * The goods of the population, in each category and quality, will be reduced as a total across ownership by the population.
  * The income for each category and quality is reduced in exchange for goods from stockpiles, which replenish the individuals' stockpiles.
    * For players, this expense is known as "personal expenses", which are deducted from the player's income.
  * How much of a specific good is purchased is determined by its price to quality ratio, compared to other goods, and how many individuals are demanding that quality of good. Purchases are distributed among the goods, even those of the same quality at a higher price, but the same quality with a lower price will be weighted to have more purchases. (Post-MVP, players can invest in marketing to shift the weight in their favor, despite the difference in price/quality.)
* Average quality of life.
  * For the MVP, quality of life is a measurement of how much of the population is buying the goods that they need and want and the services that can help them.
  * This is calculated by how effectively the population is maintaining its ratio of necessities purchased (np) to necessities required (nr), multiplied by the ratio of overall quality across all purchased necessities (qnp) to the total maximum quality (qnt) achievable for those goods, as well as the ratio of luxuries purchased (lp) to luxuries desired (ld), which is multiplied by the ratio of overall quality across all luxury purchases (qlp) to the total maximum quality (qlt) achievable for those goods, as well as the ratio of service work completed (sc) to total service work desired (sd), which is multiplied by the ratio of overall quality across all service work performed (qsp) to the total maximum quality (qst) achievable for that service work. These ratios are calculated independently for every type of necessity, luxury and service work, with all necessity ratios (np/nr * qnp/qnt) being multiplied together, then added to all luxury ratios (lp/ld * qlp/qlt), that have been multiplied together, with that then added to all service work ratios (sc/sd * qsp/qst). The result is then divided by 3, to reduce the value to within the range of 0 to 1. Using the defined variables for the above, the equation is modeled as: ((np/nr * qnp/qnt) * (...) + (lp/ld * qlp/qlt) * (...) + (sc/sd * qsp/qst) * (...)) / 3.
* Average wellbeing.
  * For the MVP, wellbeing is a measurement of how much the population is able to buy the goods that they need, and at what quality.
  * This is a sub-calculation of the quality of life, effectively being the same but without considering luxuries in the equation, thus being (np/nr * qnp/qnt) * (...) of the previous equation.
* Population change.
  * The rate at which the (worker) population changes is based on the variance of wellbeing from the expected equilibrium point, which is 0.7.
    * Greater than 0.7 wellbeing results in a population increase, less than 0.6 results in a population decrease.
  * If the wellbeing is greater than 0.95, then the quality of life is used to determine a higher rate of population increase.
* Unemployment.
  * There is a display to inform the player of how many (and what percentage) of the (worker) population is unemployed.
* Player funds.
  * The player is granted an initial amount of money as a loan.
    * Loan repayments (with interest) are automatically deducted over time from the player's funds, as part of the personal expenses.
    * This initial loan is enough to get any company to a stable state but has high enough repayments (in addition to other personal expenses) that an inactive or poorly strategizing player will be bankrupted within a relatively short time.
  * The player funds increase by any income that is leftover after any company and personal expenses.
  * The player can spend their funds on any of their companies (to hire workers or buy things) or to start new companies.
* Player sales.
  * The player is informed of how much of their goods (per company) are being sold from stockpiles, or of any contracts for their services.
    * This is displayed as a rate of sales over real-time, as well as what percentage of total sales from those stockpiles are the player's own goods.
  * The player is informed of their rate of income, per company and as a total for their funds, as an amount over real-time for their current sales.
* Player expenses.
  * The player is informed of each company's current expenses, including estimated costs from required resource use and worker wages.
  * The player is informed of their personal expenses, including the simulated costs of their necessities and luxuries, as well as their current repayment of outstanding loans.
  * A player that runs out of money and has negative cashflow will accumulate debt (negative funds). If the player remains in debt for some time, they are forced to declare bankruptcy and have effectively lost as a game. Their 'individual' will be transferred from the player population to the worker population, where it will be considered the same as all other workers.
* Lost player observation mode.
  * A player that has declared bankruptcy (and lost the game) can observe the changing statistics of the game and information about what their former representative character is doing, such as who they are employed by (if anyone) or if they were 'destroyed' due to the population decreasing as the result of low wellbeing.
* Player inventory.
  * The player is informed of how much inventory they have on-hand (not in the stockpiles), per company.
  * The player is informed of how much of the stockpiles inventory is their own goods.
  * The player is informed of their capacity to satisfy additional service contracts, per company.
  * The player is informed of how much required resources they have in-stockpiles, per company.
* Player companies.
  * The player can start companies using their own funds.
  * The player can choose what good the company will make, also called the company's industry.
  * The player can choose, and change at any time, the quality of the goods being made.
* Goods production.
  * The player can choose a company that they will work at.
  * While working at a company, the company will produce its goods (if it has its required resources).
  * Production is represented by the number of goods being created over real-time.
* Hiring workers.
  * The player can hire workers to produce goods at a company, whether the player is currently working at that company or not.
  * Workers will work when required resources are available and the player has funds to pay them.
  * The player can set the rate at which workers are paid.
  * Any unemployed workers of the population are available to work, although not necessarily willing to work for relatively low pay.
  * Workers may leave for another company if the other company is willing to pay them much more.
* Transporting goods/resources.
  * Goods produced by a company must be transported to the global stockpile.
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
* Good/Service price.
  * The player can adjust the price of their goods/services.
  * This determines how much money the player receives when their goods are sold from the stockpiles or when their services are contracted.
  * This also determines how much other players may pay for a required good (for their own production/service) or for a service.
* Natural resources.
  * The game has resources that have limited availability for goods to be produced from.
  * Some of these resources have a starting amount and replenish over time, unless they are overconsumed, others have a mostly pre-set amount.
    * Some resources are related to one another, such as forests and open land. As forests are consumed, open land increases, and as forests are planted, open land decreases.
  * The amount of constant change occurring for a resource is shown to the player.
    * For example, there is an initial number of wild animals per an area of land, and their numbers increase over time at a rate based on how many there currently are and how much open land or forests they occupy. That rate of increase minus the current rate of consumption (from hunters) is shown.
  * Players can sell some natural resources, such as land.
* Player ranking.
  * Players can view their current rankings for:
    * Available funds (how rich the player is).
    * Overall wealth (how valuable the player's companies are, and available funds).
    * Businesses size (how many companies and total number of workers).
* Game Ranking.
  * Players can view how their game ranks compared to other games that have been played, including details such as:
    * Population size.
    * Population wellbeing.
    * Number of players.
    * Number of companies.
    * Total global wealth (the wealth of all player businesses).

# Producible Goods

Various goods can be produced by companies, with a limited set of such goods available in the MVP. Goods are categorized by industry and have tiers of quality, where each level of quality may require different resources and worker effort to be made. The industries, the goods they can produce, their quality tiers, their required resources (with quality in parentheses), and whether the type of the good (either resource, material, tool, necessity, or luxury), for the MVP are:
* Gatherer
  1. Requires Wild Food Sources, from purchased forests, to produce raw plant-based foods (a necessity).
* Farm, specific product can be chosen.
  * Wheat
    1. Requires purchased open land and hoes (quality determines durability and effectiveness), to produce wheat (a material).
  * Plant-Based Food
    1. Requires purchased open land and hoes (quality determines durability and effectiveness), to produce raw plant-based foods (a necessity).
* Mill
  1. Requires wheat (1) and stone (quality determines durability and effectiveness) to produce flour (a material).
* Bakery
  1. Requires flour (1), stone (2), and wood (1), to produce bread, a prepared plant-based food (a necessity).
* Hunter
  1. Requires Wild Animals, from purchased forests or land, to produce hides (a material), bones (a tool), and raw meat (a necessity).
  2. Requires Wild Animals, from purchased forests or land, and carving knives (quality determines durability and effectiveness) to produce hides (a material), bones (a tool), and raw meat (a necessity).
* Leatherworking, specific product can be chosen.
  * Clothing
    1. Requires leather (1) and knives/bones (quality determines durability and effectiveness) to produce basic clothing (a necessity).
    2. Requires leather (2) and knives/bones (quality determines durability and effectiveness) to produce basic clothing (a necessity).
    3. Requires leather (3) and knives/bones (quality determines durability and effectiveness) to produce basic clothing (a necessity).
    4. Requires leather (4) and knives/bones (quality determines durability and effectiveness) to produce basic clothing (a necessity).
    5. Requires hides (for fur), leather (3), and knives/bones (quality determines durability and effectiveness) to produce fur clothing (a luxury).
    6. Requires hides (for fur), leather (4), knives/and bones (quality determines durability and effectiveness) to produce fur clothing (a luxury).
  * Bags
    1. Requires leather (1) and knives/bones (quality determines durability and effectiveness) to produce a bag (a tool and a luxury).
    2. Requires leather (2) and knives/bones (quality determines durability and effectiveness) to produce a bag (a tool and a luxury).
    3. Requires leather (3) and knives/bones (quality determines durability and effectiveness) to produce a bag (a tool and a luxury).
    3. Requires leather (4) and knives/bones (quality determines durability and effectiveness) to produce a bag (a tool and a luxury).
* Tannery
  1. Requires hides (1) and tannin (1), to produce leather.
  2. Requires hides (2) and tannin (1), to produce leather.
  3. Requires hides (2) and tannin (2), to produce leather.
  4. Requires hides (2) and tannin (3), to produce leather.
* Tannin
  1. Requires and consumes purchased forests, produces the basic tannin (a material) and open land (a resource).
  2. Requires plant-based food (1), produces a pseudo tannin (a material).
  3. Requires Chromium Sulfate (not available in MVP), produces artificial tannin (a material).
* Stoneworker
  1. Requires and slowly consumes purchased stone fields, produces stone (a material).
  2. Requires and slowly consumes purchased stone fields and shovels/pickaxes (quality determines durability and effectiveness), produces stone (a material).
* Logger
  1. Requires and consumes purchased forests, produces wood (a material) and open land (a resource).
  2. Requires and consumes purchased forests and axes (quality determines durability and effectiveness), produces wood (a material) and open land (a resource).
* Toolmaker, specific product can be chosen.
  * Hoe
    1. Requires wood (1), to produce a hoe (a tool).
    2. Requires wood (1) and stone (1), to produce a hoe (a tool).
    3. Requires wood (2) and stone (2), to produce a hoe (a tool).
  * Axe
    1. Requires wood (1) and stone (1), to produce an axe (a tool).
    2. Requires wood (2) and stone (2), to produce an axe (a tool).
  * Shovel
    1. Requires wood (1), to produce a shovel (a tool).
    2. Requires wood (1) and stone (1), to produce a shovel (a tool).
    3. Requires wood (2) and stone (2), to produce a shovel (a tool).
  * Pickaxes
    1. Requires wood (1) and stone (1), to produce a pickaxe (a tool).
    2. Requires wood (2) and stone (2), to produce a pickaxe (a tool).
  * Hammer
    1. Requires wood (1), to produce a hammer (a tool).
    2. Requires wood (1) and stone (1), to produce a hammer (a tool).
    3. Requires wood (2) and stone (2), to produce a hammer (a tool).
  * Carving Knives
    1. Requires wood (1) and stone (1), to produce a carving knife (a tool).
    2. Requires wood (2) and stone (2), to produce a carving knife (a tool).
* Woodworker, specific product can be chosen.
  * Wooden Wheel
    1. Requires wood (2) and axes/hammers (quality determines durability and effectiveness), to produce wooden wheels (a tool).
  * Cart
    1. Requires wood (2), wooden heels (1), and axes/hammers (quality determines durability and effectiveness), to produce a cart (a tool and a luxury).
* House Builder
  1. Requires wood (1), stone (1), axes/hammers (quality determines durability and effectiveness), and consumes purchased open land, to produce a simple and small house (a necessity).
  2. Requires wood (2), stone (2), axes/hammers (quality determines durability and effectiveness), and consumes more purchased open land, to produce a medium house (a necessity).
  3. Requires more wood (2), more stone (2), more axes/hammers (quality determines durability and effectiveness), and consumes even more purchased open land, to produce a large house (a luxury).

Some goods will expire after a certain amount of time. These expirations are defined generally here:
* Raw plant-based foods - short expiration
* Raw meat - very short expiration
* Prepared plant-based foods - mid-length expiration

# Providable Services

Some companies provide services that are helpful to the production of goods or the sustainability of an industry. Companies can generally perform these services themselves, but it takes away from production time and requires more resources to be purchased, so these service companies exist to provide an alternative way for the services to be completed. Services also have quality tiers, which can impact how effectively the service is done. The services, their quality tiers, their required resources, and what they do for the MVP are:
* Forester
  1. Requires and consumes open land, and shovels (quality determines durability and effectiveness), to produce forests over a long work time.
* Transportation
  1. No required resources (just workers), moves goods from/to the stockpiles at the slowest rate.
  2. Requires bags (quality determines durability), moves goods from/to the stockpiles at the second slowest rate.
  3. Requires carts (quality determines durability), moves goods from/to the stockpiles at a medium rate.

# Natural Resources

Natural resources are game limited base resources that are available to all companies for the simplest goods to be produced from. Some companies only require other goods to be produced, in which they do not directly rely on natural resources. Natural resources have relationships between each other, with some being primarily static (in relation to other resources) and others replenishing over time. The natural resources and how/if they replenish over time for the MVP are:
* Forests - Wooded land; replenishes gradually on its own as long as there is existing forests and open land.
  * Can host a greater number of wild animals than open land.
  * Can host wild food sources (e.g., mushrooms and berries).
  * Increases inforests decreases open land.
* Open Land - Land that is unoccupied by forests. Does not change on its own.
  * Can host a smaller number of wild animals than forests.
* Stone Fields - Land that has harvestable stone (either on surface or beneath).
* Wild Animals - Animals that can be hunted for goods production (e.g., meat and hides). Hosted in forests and open land, with a gradual increase up to the number of animals that the land can support, based on the previous number of animals, with a small number of animals migrating from other land as an additional increase.
  * Migration does not occur if there are no wild animals remaining across all land.
* Wild Food Sources - Food that can be gathered from the forest in which they are hosted. Replenishes with a gradual increase up to the amount of food that the forest can support, with a small number of sources coming from other land as an additional increase.
  * Migration does not occur if there are no wild food sources remaining across all land.