# 🎬 Movie Recommendation System  

## 📌 Overview  
This project builds a **movie recommendation system** using the **MovieLens dataset**.  
The system uses collaborative filtering techniques to find correlations between user ratings and recommend similar movies.  

## 📊 Dataset  
- **u.data** → contains user ratings (user_id, item_id, rating, timestamp).  
- **Movie_Id_Titles** → provides the mapping between `item_id` and actual movie titles.  

The datasets are merged to associate ratings with movie titles.  

## 🔍 Exploratory Data Analysis (EDA)  
- Calculated the **average ratings** and the **number of ratings** per movie.  
- Identified the most-rated movies (*Star Wars (1977)*, *Contact (1997)*, *Fargo (1996)*).  
- Plotted distributions of ratings and number of ratings.  
- Observed that more popular movies had higher reliability in their average ratings.  

## 🧩 Building the Recommendation System  
1. **Created a user-movie ratings matrix** using a pivot table.  
2. **Calculated correlations** between movies using user rating patterns.  
3. Built recommendation logic for two example movies:  
   - **Star Wars (1977)**  
   - **Liar Liar (1997)**  

### ✅ Results  
- Movies most correlated with **Star Wars (1977)**:  
  - *Empire Strikes Back (1980)*  
  - *Return of the Jedi (1983)*  
  - *Raiders of the Lost Ark (1981)*  

- Movies most correlated with **Liar Liar (1997)**:  
  - *Batman Forever (1995)*  
  - *The Mask (1994)*  
  - *Con Air (1997)*  

These results show that the recommendation system successfully groups movies by **genre, theme, and audience preference**.  

## 🚀 Conclusion  
This project demonstrates:  
- The importance of combining **ratings data** with **movie metadata**.  
- How collaborative filtering can reveal hidden relationships between movies.  
- A working example of a **basic recommendation engine**, which can be expanded using more advanced ML techniques like SVD, matrix factorization, or deep learning.  

---

👉 Next Steps: Implement **content-based filtering** or hybrid models for better personalization.
