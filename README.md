# SQL_25

HW_1

select ad_date, 

spend, 

clicks,

spend/clicks as spend_to_clicks 

from ads_analysis_goit_course.public.facebook_ads_basic_daily

where clicks > 0

order by ad_date DESC

HW_2
select *
from ads_analysis_goit_course.public.facebook_ads_basic_daily

--SQL-запит, що вибере з таблиці конкретні поля, розрахує для кожної дати та id кампанії такі метрики
CPC
CPM
CTR
ROMI

select ad_date,
campaign_id,
sum (spend) as sum_spend,
sum (impressions) as sum_impressions,
sum (clicks) as sun_clicks,
sum (value) as sum_value,
sum(spend):: numeric/sum(clicks)::numeric as CPC,
sum(spend)::numeric/sum(impressions)::numeric*1000 as CPM,
sum(clicks)::numeric/sum(impressions)::numeric *100 as CTR,
(sum(value)-sum(spend))/sum(value)::numeric*100 as ROMI
from ads_analysis_goit_course.public.facebook_ads_basic_daily
where campaign_id is not null
group by 1,2
having sum(clicks) >0;

