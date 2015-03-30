
## Sales reporting

Problem:

**Distribution statistics hell**: https://github.com/lrqdo/back-web/blob/master/src/Lrqdo/Domain/Repository/DistributionRepository.php#L122-L302
 - It's really hard to understand
 - Even harder for testing
 - And it also fights against you if you wanna change something

 - Lot's of duplicated same thing:
    - https://github.com/lrqdo/back-web/blob/master/src/Lrqdo/Application/ApiBundle/ApiResource/Distribution/DistributionMonitoringResource.php#L43-L57
    - https://github.com/lrqdo/back-web/blob/master/src/Lrqdo/Application/ApiBundle/ApiResource/Distribution/DistributionMonitoringResource.php#L100-L118
    - https://github.com/lrqdo/back-web/blob/master/src/Lrqdo/Application/ApiBundle/ApiResource/Distribution/DistributionMonitoringResource.php#L140-L143
    - https://github.com/lrqdo/back-web/blob/master/src/Lrqdo/Application/ApiBundle/ApiResource/Distribution/StatisticsByMember/OrderResource.php#L79-L81
    - In distribution summary document: https://github.com/lrqdo/back-web/blob/master/src/Lrqdo/Domain/ValueObject/Value/FarmerDistributionSummary.php#L31-L44
    - In purchase order document:: https://github.com/lrqdo/back-web/blob/master/src/Lrqdo/Domain/ValueObject/Value/FarmerPurchaseOrder.php#L28-L67



### What's really matters for sale's monitoring/reporting ?

It's only users orders which can be filtered any criterium such as orders `confirmed` or `shipped` etc.

So it's all we need, we can have general representation for that. https://github.com/nclavaud/back-web/blob/follow_sale_by_farm/src/Lrqdo/Domain/Sales/Reporting/ReadModel/OrderItemDetail.php


### So let's reconsider the problem:

All representation of the order reporting can be various view: For example:
    Follow sale by farm:
     - Member view: Farm\Member\Product\Offer\OrderItem
     - Product view: Farm\ProductType\Product\Offer\OrderItem
     - Daily orders: Farm\Distribution\ProductType\Product\Offer\OrderItem

So all we need to do is building hierarchy tree mechanism that represents the user's perspective.

Let's take a look at code: 
    
**Repository**

    - Before: https://github.com/lrqdo/back-web/blob/master/src/Lrqdo/Domain/Repository/DistributionRepository.php#L219-L241
    - After: https://github.com/nclavaud/back-web/blob/follow_sale_by_farm/src/Lrqdo/Domain/Sales/Reporting/Repository/SaleMonitoringRepository.php#L27-L44

** CRiterium **
    - Before: https://github.com/lrqdo/back-web/blob/master/src/Lrqdo/Domain/Repository/DistributionRepository.php#L219-L241
    - After:  https://github.com/nclavaud/back-web/blob/follow_sale_by_farm/src/Lrqdo/Domain/Sales/Reporting/Criterium/Farm/FollowSaleCriterium.php#L24-L25

And for grouping:
    - Before: https://github.com/lrqdo/back-web/blob/master/src/Lrqdo/Application/ApiBundle/ApiResource/Distribution/DistributionMonitoringResource.php#L41-L69, https://github.com/lrqdo/back-web/blob/master/src/Lrqdo/Domain/ValueObject/Value/FarmerDistributionSummary.php#L33 
    - After: https://github.com/nclavaud/back-web/blob/follow_sale_by_farm/src/Lrqdo/Domain/Sales/Reporting/Grouping/FarmGroupByMemberView.php



### Key points:

 - More related functionalities are in one point (around Sale\Reporting)
 - Dynamically building tree (needs to be improved)
 - It's own service
 - Testable


### In finally, it's unit tested! 
https://github.com/nclavaud/back-web/blob/follow_sale_by_farm/src/Lrqdo/Domain/Sales/Reporting/Tests/GroupingTest.php