Data Wrangling & Cleaning
================

## About

I stumbled across the [Open-Source Psychometrics
Project](https://openpsychometrics.org/) (OSPP) via a friend’s Twitter
post: they had just taken a personality assessment quiz and posted a
collage of pop culture characters they closely matched with. Since I
grew up in the BuzzFeed era, I was immediately suckered in (I took my
test and was not mad about the results - I’m somewhere between Maeve
from Westworld and Donna from Suits).

After taking my own personality assessment quiz, I started to explore
their site. OSPP had collected TONS of personality data, not just about
people like me, but about people’s perception of different pop culture
characters. In fact, they have over 1000 characters cataloged with
scores across 400 different personality type attributes.

OSPP also makes the data readily available on their site via zip files.
However, the files are heavily codified and require lookups to translate
IDs for characters and questions. So I set forth on a mission: scrape
the data!

## Navigating Site Directories

First step I took was navigating different directories within the site.
Character information is stored in directories but what I’ll refer to as
a **universe** (can be a series, a movie, or even a book). Examples of a
universes include Westworld, The Dark Knight, and Game of Thrones.

Let’s take a look at characters from the Game of Thrones using `rvest`.

``` r
library(rvest)
library(tidyverse)
library(kableExtra)

#URL for Game of Thrones characters
url_got<-'https://openpsychometrics.org/tests/characters/stats/GOT/'

#get the html file
html_got<-url_got%>%read_html()

#Scrape table on page using rvest
data_got<-html_got%>%
  html_elements("table")%>%
  #there are two tables, select the first one
  .[1]%>%
  html_table%>%
  .[[1]]

#preview data
kable(head(data_got,5))
```

<table>
 <thead>
  <tr>
   <th style="text-align:right;"> Notability </th>
   <th style="text-align:left;"> Name </th>
  </tr>
 </thead>
<tbody>
  <tr>
   <td style="text-align:right;"> 90.8 </td>
   <td style="text-align:left;"> Tyrion Lannister </td>
  </tr>
  <tr>
   <td style="text-align:right;"> 90.0 </td>
   <td style="text-align:left;"> Arya Stark </td>
  </tr>
  <tr>
   <td style="text-align:right;"> 86.8 </td>
   <td style="text-align:left;"> Daenerys Targaryen </td>
  </tr>
  <tr>
   <td style="text-align:right;"> 86.7 </td>
   <td style="text-align:left;"> Jon Snow </td>
  </tr>
  <tr>
   <td style="text-align:right;"> 82.4 </td>
   <td style="text-align:left;"> Cersei Lannister </td>
  </tr>
</tbody>
</table>

But what about drilling down into the questionnaire results about
characters and their personality traits? For that, we need the `href`
links attached to each name in our character table.

``` r
#get  links with rvest
links_got<-html_got%>%
   html_elements("table")%>%
  .[1]%>%
  html_elements("a")%>%
  html_attr("href")

#create a new field for links. concatenate the base link with the href for each character (child directory)
data_got$link<-paste0(url_got,links_got)

#preview data
kable(head(data_got,5))
```

<table>
 <thead>
  <tr>
   <th style="text-align:right;"> Notability </th>
   <th style="text-align:left;"> Name </th>
   <th style="text-align:left;"> link </th>
  </tr>
 </thead>
<tbody>
  <tr>
   <td style="text-align:right;"> 90.8 </td>
   <td style="text-align:left;"> Tyrion Lannister </td>
   <td style="text-align:left;"> https://openpsychometrics.org/tests/characters/stats/GOT/2/ </td>
  </tr>
  <tr>
   <td style="text-align:right;"> 90.0 </td>
   <td style="text-align:left;"> Arya Stark </td>
   <td style="text-align:left;"> https://openpsychometrics.org/tests/characters/stats/GOT/5/ </td>
  </tr>
  <tr>
   <td style="text-align:right;"> 86.8 </td>
   <td style="text-align:left;"> Daenerys Targaryen </td>
   <td style="text-align:left;"> https://openpsychometrics.org/tests/characters/stats/GOT/3/ </td>
  </tr>
  <tr>
   <td style="text-align:right;"> 86.7 </td>
   <td style="text-align:left;"> Jon Snow </td>
   <td style="text-align:left;"> https://openpsychometrics.org/tests/characters/stats/GOT/1/ </td>
  </tr>
  <tr>
   <td style="text-align:right;"> 82.4 </td>
   <td style="text-align:left;"> Cersei Lannister </td>
   <td style="text-align:left;"> https://openpsychometrics.org/tests/characters/stats/GOT/27/ </td>
  </tr>
</tbody>
</table>

## Scraping More Web Data

Now that we have a list of characters for Game of Thrones, let’s take a
look at the survey data assessing different personality attributes for
**Tyrian Lannister**.

``` r
url_tyrion<-data_got$link[data_got$Name == "Tyrion Lannister"]

data_tyrion<-url_tyrion%>%
  read_html()%>%
  html_elements("table")%>%
  .[1]%>%
  html_table()%>%
  .[[1]]

#clean up headers
names(data_tyrion)<-c("item","avg_rating","rank_rating","rating_sd","number_ratings")

kable(head(data_tyrion,5))
```

<table>
 <thead>
  <tr>
   <th style="text-align:left;"> item </th>
   <th style="text-align:right;"> avg_rating </th>
   <th style="text-align:right;"> rank_rating </th>
   <th style="text-align:right;"> rating_sd </th>
   <th style="text-align:right;"> number_ratings </th>
  </tr>
 </thead>
<tbody>
  <tr>
   <td style="text-align:left;"> perceptive (not unobservant) </td>
   <td style="text-align:right;"> 95.3 </td>
   <td style="text-align:right;"> 16 </td>
   <td style="text-align:right;"> 8.4 </td>
   <td style="text-align:right;"> 44 </td>
  </tr>
  <tr>
   <td style="text-align:left;"> intellectual (not physical) </td>
   <td style="text-align:right;"> 95.2 </td>
   <td style="text-align:right;"> 11 </td>
   <td style="text-align:right;"> 9.1 </td>
   <td style="text-align:right;"> 286 </td>
  </tr>
  <tr>
   <td style="text-align:left;"> high IQ (not low IQ) </td>
   <td style="text-align:right;"> 94.3 </td>
   <td style="text-align:right;"> 74 </td>
   <td style="text-align:right;"> 11.0 </td>
   <td style="text-align:right;"> 270 </td>
  </tr>
  <tr>
   <td style="text-align:left;"> short (not tall) </td>
   <td style="text-align:right;"> 93.4 </td>
   <td style="text-align:right;"> 18 </td>
   <td style="text-align:right;"> 18.0 </td>
   <td style="text-align:right;"> 282 </td>
  </tr>
  <tr>
   <td style="text-align:left;"> 🧠 (not 💪) </td>
   <td style="text-align:right;"> 93.2 </td>
   <td style="text-align:right;"> 39 </td>
   <td style="text-align:right;"> 13.6 </td>
   <td style="text-align:right;"> 64 </td>
  </tr>
</tbody>
</table>

Looking at the data, we can definitely affirm that Tyrion *knows
things* - with a high **intellectual** score, he might know quite a few
things!

<p align="center">
<img src="https://thumbs.gfycat.com/ActualAnyDunlin-size_restricted.gif" width="60%">
</p>

## Helper Functions

Of course I wanted to repeat this process multiple times for several
characters from multiple universes. At this rate, that would require a
massive amount of typing. To make this more efficient, I created a few
helper functions to save time and keep the code clean.

``` r
#Funcrion to collect information for characters by passing in a universe directiroy ID
get_characters<-function(id){
  base_url='https://openpsychometrics.org/tests/characters/stats/'
  url=paste0(base_url,id)
  
  table=url%>%
    read_html()%>%
    html_elements("table")%>%
    .[1]
  
  data=table%>%
    html_table()%>%
    .[[1]]%>%
    rename(notability=1, name=2)
  
  href=table%>%
    html_elements("a")%>%
    html_attr("href")%>%
    str_replace("\\/","")
  
  #create IDs
  data$uni_id=id 
  data$uni_char_id = href
  data$id = paste0(data$uni_id,data$uni_char_id)
  data$link = paste0('https://openpsychometrics.org/tests/characters/stats/',id,"/",data$uni_char_id)
  data$image_link = paste0("https://openpsychometrics.org/tests/characters/test-resources/pics/",id,"/",data$uni_char_id,".jpg")
  data|>select(id, uni_id, name, notability, link, image_link)
}



#Function to scrape personality stats by character url
get_stats<-function(url){
  html = url%>%read_html()
  
  character = html%>%
    html_elements("h3")%>%
    head(1)%>%
    html_text()
  
  data= html%>%
    html_elements("table.zui-table")%>%
    html_table()%>%
    .[[1]]
  
  names(data)=c("item","avg_rating","rank","rating_sd","number_ratings")
  data$character = str_replace(character," Descriptive Personality Statistics","")
  
  data
}
```

## Loop, There it Is!

With our new custom functions, all wee need to do is put it together in
a loop to collect our data. To save time, we’ll use a small subset of
**universes** for our walk through.

``` r
#List of universes
df_universe<-data.frame(
  id = c("TL","WSW"),
  name=c("Ted Lasso","Westworld")
)

#create empty data frame before loop 
df_characters<-data.frame()
for(id in df_universe$id){
  temp_data<-get_characters(id)
  df_characters<-rbind(df_characters,temp_data)
}

#repeat loop process for character personality data
df_stats<-data.frame()
for(url in df_characters$link){
  temp_data_stats<-get_stats(url)
  temp_data_stats$char_id<-df_characters$id[df_characters$link==url]
  df_stats <-rbind(df_stats,temp_data_stats)
}
```

## Cleaning It Up

After taking some time to explore the data, I noticed the items were not
all standardized, labels were dependent on rating results. For instance,
one item might say “extroverted (not introverted”) and another might say
“introverted (not extroverted)”. Take a look at these two Westworld
characters:

``` r
example<-df_stats%>%
  filter(character %in% c("Dolores Abernathy","Bernard Lowe")
         & grepl("extrovert",item))%>%
  select(character, item, avg_rating)

kable(head(example,5))
```

<table>
 <thead>
  <tr>
   <th style="text-align:left;"> character </th>
   <th style="text-align:left;"> item </th>
   <th style="text-align:right;"> avg_rating </th>
  </tr>
 </thead>
<tbody>
  <tr>
   <td style="text-align:left;"> Dolores Abernathy </td>
   <td style="text-align:left;"> extrovert (not introvert) </td>
   <td style="text-align:right;"> 62.6 </td>
  </tr>
  <tr>
   <td style="text-align:left;"> Bernard Lowe </td>
   <td style="text-align:left;"> introvert (not extrovert) </td>
   <td style="text-align:right;"> 84.5 </td>
  </tr>
</tbody>
</table>

They are two sides of the same coin - one character has a high rating on
one side of the spectrum (Dolores is an extrovert) while the other has a
high rating on the opposite end (Bernard is an introvert).

<p align="center">
<img src="https://winteriscoming.net/files/2018/06/dolores-and-arnold-in-westworld.jpg" width="60%">
</p>

We’ll try to clean this up to standardize the items using `dplyr`.
Instead of these opposite labels, **question** (what the item is
measuring) and **personality** (the outcome). In this example, the
question will be *extrovert/introvert* and the personality will be
*extrovert* or *introvert* depending on the character.

``` r
cleaned_stats<-df_stats%>%
  #join information from supporting tables, e.g. universe name
  left_join(df_characters%>%select(id, uni_id), by=c("char_id"="id"))%>%
  left_join(df_universe, by=c("uni_id"="id"))%>%
  #rename columns
  rename(uni_name=name, char_name=character)%>%
  #copy the item to a new column, "personality"
  mutate(personality=item)%>%
  #split item out based on delimiter, here we'll use "(not"
  separate(item, into=c("item1","item2"), sep=" \\(not ")%>%
  #remove the parentheses
  mutate(item2=str_replace(item2,"\\)",""))%>%
  rowwise()%>%
  #sort the pair of items and combine them back together to create question field
  mutate(question = paste(sort(c(item1,item2)), collapse="/"),
         personality = str_replace(personality, "\\s*\\([^\\)]+\\)",""),)%>%
  #reorder dataset columns
  select(char_id, char_name, uni_id, uni_name, question, personality, avg_rating, rank, rating_sd, number_ratings)


new_example<-cleaned_stats%>%
  filter(char_name %in% c("Dolores Abernathy","Bernard Lowe")
         & grepl("extrovert",question))%>%
  select(char_name, question, personality, avg_rating)

#previve data
kable(head(new_example,5))
```

<table>
 <thead>
  <tr>
   <th style="text-align:left;"> char_name </th>
   <th style="text-align:left;"> question </th>
   <th style="text-align:left;"> personality </th>
   <th style="text-align:right;"> avg_rating </th>
  </tr>
 </thead>
<tbody>
  <tr>
   <td style="text-align:left;"> Dolores Abernathy </td>
   <td style="text-align:left;"> extrovert/introvert </td>
   <td style="text-align:left;"> extrovert </td>
   <td style="text-align:right;"> 62.6 </td>
  </tr>
  <tr>
   <td style="text-align:left;"> Bernard Lowe </td>
   <td style="text-align:left;"> extrovert/introvert </td>
   <td style="text-align:left;"> introvert </td>
   <td style="text-align:right;"> 84.5 </td>
  </tr>
</tbody>
</table>
