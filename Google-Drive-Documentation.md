CSC4693

	|- Faculty Data	
		|- CSU Data
			|- **Separate CSU Data**
				|- The basic structure of all of these parquets are:
					|- Name
					|- School
					|- Department
					|- Title
				|- Some can include, start_year, year, or major
			|- **csu_bucket_pay_stats_by_year_campus_2013-2024.parquet**
				|- Has 5 big stats for each campus, each year, per department
				|- Created by: Kaitlyn Carrillo
				|- Original File Creator: CSU_Pipeline.ipynb
				|- Rows: 2,401
				|-Columns:
					|- year_transparentCA
					|-school
					|-bucket
					|-mean
					|-median
					|-std
					|-quantile_75
					|-quantile_25
			|-**csu_cleaned_joined_pay_2013-2024.parquet**
				|- This is the combined CSU parquet that includes all csu scraping data and pay WITHOUT BUCKETS
				|- Created by: Kaitlyn Carrillo
				|- Original File Creator: CSU_Pipeline.ipynb
				|- Rows: 103,616
				|-Columns:
					|- Name
					|- Job
					|- base
					|-overtime
					|-other
					|-totalpay
					|-totalbenefits
					|-totalpaybenefits
					|-title
					|-department_scraped
					|-school
					|-year_scrapped
					|-major
					|-start_date
			|-**transparent_california_filtered_csu_salaries_2013-2024.parquet**
				|- This has the filtered csu salaries from the transparent california that only includes the faculty and lecturers
				|- Created by: Kaitlyn Carrillo
				|- Original File Creator: Transparent_California_CSU_Pay_Pipeline.ipynb
				|- Rows: 366,682
				|-Columns:
					|- Name
					|-Job
					|-Department
					|-base
					|-overtime
					|-other
					|-benefitshw
					|-totalpay
					|-totalbenefits
					|-totalpaybenefits
					|-notes
					|-year
					|-agency
					|-status
			|-**transparent_california_no_dup_filtered_csu_salaries_2013-2024.parquet**
				|-This has the filtered csu salaries from the transparent california that only includes the faculty and lecturers with no dups in each year
				|- Created by: Kaitlyn Carrillo
				|- Original File Creator: Transparent_California_CSU_Pay_Pipeline.ipynb
				|- Rows: 362,661
				|-Columns:
					|- Name
					|-Job
					|-Department
					|-base
					|-overtime
					|-other
					|-benefitshw
					|-totalpay
					|-totalbenefits
					|-totalpaybenefits
					|-notes
					|-year
					|-agency
					|-status
					
		|-UC Data
			|-**Uc-faculty_2013-2024.parquet**
				|- Puts UC faculty data into a parquet
				|-Created by: McCay Ruddick
				|- Original File Creator: UC_Pipeline.ipynb
				|-Rows: 
				|-Columns:
					|- Year
					|-Campus
					|- First_name
					|- Last_name
					|- Title_name
					|- Department
					|- Base_pay
					|- Gross_pay
					|- Overtime_pay
					|- Other_pay
			
		   |-**Uc_bucket_pay_stats_by_year_campus.parquet**
			    |- Mean, Median, Standard Deviation, 75% Quantile, and 25% Quantile of bucketed UC faculty data
			    |- Created by: Kaitlyn Carrillo
			    |- Original File Creator: UC_Pipeline.ipynb
			    |- Columns:
				    |- Year
				    |- Campus
				    |- Bucket
				    |- Mean
				    |- Median
				    |- Standard Deviation
				    |- 25% Quartile
				    |- 75% Quartile
		   |-**Uc_faculty_timeseries.parquet**
			    |- Created by: Sean McCormick
			    |- Original File Creator: uc_faculty_timeseries.py
			    |- Rows: 
			    |- Columns:
				    |- Year
					|- Bucket
					|- Series
					|- N
					|- Median_gross
					|- Median_base
		|- Old Data
			|-**csu_dep_bucket_cleaned_salaries_2024.parquet**
				|- Created by: Grace Williams
			    |- Original File Creator: ???
			    |- Rows: 7,397
			    |- Columns:
				    |- year_transparentCA
					|- School
					|- Name
					|- Title
					|-original_department
					|- Department
					|- Base_pay
					|- Total_pay
					|- Overtime_pay
					|- Other_pay
			|-**transparent_california_csu_faculty_2024.parquet**
				|- This includes only 2024 transparent calfornia data
				|- Created by: Sam Phan
			    |- Original File Creator: ???
			    |- Rows: 31,410
			    |- Columns:
				    |- Name
				    |- Jobs
				    |- Department
				    |-Base
				    |-Overtime
				    |-Other
				    |-benefitsee
				    |-benefitser
				    |-benefitsdc
				    |-benefitshw
				    |-ual
				    |-totalpay
				    |-totalbenefits
				    |-totalpaybenefits
				    |-notes
				    |-year
				    |-agency
				    |-status

			|-**csu_joined_pay.parquet**
				|- Created by: Grace Williams
			    |- Original File Creator: ???
			    |- Rows: 15,501
			    |- Columns:
				    |- Name
				    |- Jobs
				    |- Department
				    |-Base
				    |-Overtime
				    |-Other
				    |-benefitsee
				    |-benefitser
				    |-benefitsdc
				    |-benefitshw
				    |-ual
				    |-totalpay
				    |-totalbenefits
				    |-totalpaybenefits
				    |-notes
				    |-year
				    |-agency
				    |-status
				    |-title
				    |-department_scraped
				    |-school
				    |-year_scraped
				    |-major
				    |-source_url
				    |-start_date
	|- Student Data
		|- **student_pay_stats.parquet**
			|-5 big stats on student data
				|- Created by: Kaitlyn Carrillo
				|- Original File Creator: Student_pipeline.ipynb
				|- Rows: 325
				|- Columns:
					|- Institution
					|-Department
					|-mean_earn_mdn_1yr
					|-median_earn_mdn_1yr
					|-std_earn_mdn_1yr
					|-quantile_25_earn_mdn_1yr
					|-quantile_75_earn_mdn_1yr
					|-mean_earn_mdn_4yr
					|-median_earn_mdn_4yr
					|-std_earn_mdn_4yr
					|-quantile_25_earn_mdn_4yr
					|-quantile_75_earn_mdn_4yr
					|-mean_earn_mdn_5yr
					|-median_earn_mdn_45yr
					|-std_earn_mdn_5yr
					|-quantile_25_earn_mdn_5yr
					|-quantile_75_earn_mdn_5yr
		|-**earning_buckets.csv**
			|- student data buckets
				|- Created by: Kaitlyn Carrillo
				|- Rows: 262
				|- Columns:
					|- program
					|- department
		|- **Student-earnings.parquet**
			|- Creator: Kaitlyn Carrillo
			|- Original File Creator: student_pipeline.ipynb
			|- Rows: 4,407
			|- Columns:
				|- Unitid
				|- Institution
				|- System
				|- City
				|- State
				|- Undergrad_enrollment
				|- Cipcode
				|- Program
				|- credlev
				|- completions
				|- Earn_mdn_1yr
				|- Earn_mdn_4yr
				|- Earn_mdn_5yr
				|- Earn_count_1yr
				|- Earn_count_4yr
				|- Earn_count_5yr
				|- Status_1yr
				|- Status_4yr
				|- status_5yr'
		|-**student_earnings_timeseries.parquet**
			|- Creator: Nic Carboni
			|- Original File Creator: student_pipeline.ipynb
			|- Rows: 1,015
			|- Columns:
				|- pool_start
				|- pool_emd
				|- award_pool
				|- measured_cy
				|- dollar_year
				|- horizon
				|- metric
				|- system
				|- bucket
				|- credlev
				|- credential
				|- n
				|- n_programs
				|- n_supressed
				|- earn_mdn_1yr_wavg
	|- Raw data files
		|- **all_csu_scraped_data_combined.parquet**
				|- This has the filtered csu salaries with just the faculty and lecturers
				|- Created by: Kaitlyn Carrillo
				|- Original File Creator: all_csu_data_scrapers.ipynb
				|- Rows: 17,313
				|-Columns:
					|- Name
					|-Title
					|-School
					|-Department
					|-Year
					|-Major
					|-Start_date
	|- USE THIS DATA
			|-**Cleaned_uc_salaries_with_buckets_2013-2024.parquet**
				|- UC faculty data in buckets with salaries and names between 2013-2024
				|- Created by: Kaitlyn Carrillo
				|- Original File Creator: UC_Pipeline.ipynb
				|- Rows: 246,254
				|- Columns:
					|- Year
					|- Campus
					|- First_name
					|- Last_name
					|- Title_name
					|- Original_Department
					|- Department
					|- Base_pay
					|- Gross_pay
					|- Overtime_pay
					|- Other_pay
			|- **Student-earnings-with-buckets.parquet**
				|- Student data in buckets with salaries and names for 2024
					|- Created by: Kaitlyn Carrillo
					|- Original File Creator: Student_pipeline.ipynb
					|- Rows: 4,407
					|- Columns:
						|- Institution
						|- Program
						|- earn_mdn_1yr
						|- earn_mdn_4yr
						|- earn_mdn_5yr
						|- earn_count_1yr
						|- earn_count_4yr
						|- earn_count_5yr
						|- department
			|-**csu_depbucket_cleaned_joined_pay_2013-2024.parquet**
				|- CSU Faculty data in buckets with salaries and names between 2013-2024
				|- Created by: Kaitlyn Carrillo
				|- Original File Creator: CSU_Pipeline.ipynb
				|- Rows: 72,066
				|- Columns:
					|- year_transparentCA
					|- school
					|- name
					|- title
					|- original_department
					|- department
					|- total_pay
					|- base_pay
					|- overtime_pay
					|- other_pay
