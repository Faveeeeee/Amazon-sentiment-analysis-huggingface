
# Amazon Product Sentiment Analysis Using Hugging Face Transformers

## Project Overview

This project analyzes customer sentiment from 1,000 Amazon product reviews using a pre-trained transformer model from Hugging Face. The goal is to understand customer satisfaction patterns and identify actionable insights for product improvement.

## Key Findings

**Sentiment Distribution:**
- 42.0% gave 5 stars (extremely satisfied)
- 30.0% gave 1 star (extremely dissatisfied)
- 12.3% gave 2 stars
- 6.6% gave 3 stars
- 9.1% gave 4 stars

**Business Insight:** The bimodal distribution (concentration at 5 stars and 1 star) reveals a polarizing product. Rather than a mediocre product with mostly 3-4 star ratings, this suggests the product works exceptionally well for certain customers but fails for others. This presents an opportunity: analyze the 1-star reviews to identify specific pain points, then either improve the product or better target customers who would benefit from its strengths.

![Sentiment Distribution](sentiment_distribution.png)

## Technologies Used

- **Hugging Face Transformers** - Pre-trained NLP models
- **Python** - Programming language
- **Pandas** - Data manipulation
- **Matplotlib & Seaborn** - Data visualization
- **Google Colab** - Development environment

## Model Details

**Model:** [LiYuan/amazon-review-sentiment-analysis](https://huggingface.co/LiYuan/amazon-review-sentiment-analysis)

This model is a fine-tuned BERT variant specifically trained on Amazon customer reviews. It predicts sentiment as star ratings (1-5 stars), providing more granular sentiment classification than binary positive/negative models.

**Why this model?**
- Domain-specific: Trained on Amazon review language patterns
- Granular output: 5-point scale rather than binary classification
- High accuracy: 80% on evaluation set

## Dataset

**Source:** Amazon Polarity Dataset from Hugging Face Datasets library

**Size:** 1,000 product reviews (subset of 3.6M total reviews)

**Content:** Customer reviews with star ratings

## Project Structure

```
amazon-sentiment-analysis-huggingface/
├── README.md                                    # Project documentation
├── amazon_sentiment_analysis.ipynb              # Jupyter notebook with full analysis
├── sentiment_distribution.png                   # Visualization of results
├── amazon_sentiment_analysis_results.csv        # Detailed predictions with review text
└── requirements.txt                             # Python dependencies
```


## Future Improvements

- **Text Analysis:** Use NLP techniques (word clouds, topic modeling) to identify common themes in 1-star vs 5-star reviews
- **Model Comparison:** Compare this Amazon-specific model against general-purpose models (BERT, RoBERTa) to quantify domain adaptation benefits
- **Real-time Analysis:** Build a Streamlit web app where users can input product URLs and get instant sentiment analysis
- **Aspect-Based Sentiment:** Identify sentiment toward specific product aspects (price, quality, shipping, customer service)

## Contact

**Favour Amafonye**

- GitHub: [@faveeeeee](https://github.com/faveeeeee)
- LinkedIn: www.linkedin.com/in/favour-amafonye-8613ab2ba
- Email: amafonyefavour@gmail.com

## Acknowledgments

- **Hugging Face** for providing the transformers library and model hub
- **LiYuan** for the Amazon review sentiment model
- **Amazon Polarity Dataset** for the review data

---

