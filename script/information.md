Bronze Bucket Name - yt-data-pipeline-brozne-ap-south-1-rohit
Silver Bucket Name - yt-data-pipeline-silver-ap-south-1-rohit
Gold Bucket Name - yt-data-pipeline-gold-ap-south-1-rohit
 
Script Bucket Name - yt-data-pipeline-script-ap-south-1-rohit 

SNS ARN - arn:aws:sns:ap-south-1:085193943376:yt-data-pipeline-alerts-rohit:9af3e382-1168-4d48-8680-e5d47f4135b7

Glue brozne - yt_pipeline_bronze_rohit
Glue silver - yt_pipeline_silver_rohit
Glue gold - yt_pipeline_gold_rohit

--bronze_database yt_pipeline_bronze_rohit 
--bronze_table raw_statistics 
--silver_bucket yt-data-pipeline-silver-ap-south-1-rohit
--silver_database yt_pipeline_silver_rohit 
--silver_table clean_statistics

--silver_database yt_pipeline_silver_rohit 
--gold_bucket yt-data-pipeline-gold-ap-south-1-rohit
--gold_database yt_pipeline_gold_rohit