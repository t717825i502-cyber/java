package demo2;
import java.util.*;
abstract class Subscriber {
private String id;
private String name;
1
2
private String email;
private List<String> preferences;
private String plan;
public Subscriber(String id, String name, String email, List<String> preferences, String plan) {
 this.id = id;
 this.name = name;
 this.email = email;
 this.preferences = preferences;
 this.plan = plan;
}
public String getId() { return id; }
public String getName() { return name; }
public String getEmail() { return email; }
public List<String> getPreferences() { return preferences; }
public String getPlan() { return plan; }
protected void setPlan(String plan) { this.plan = plan; } 
public abstract List<Article> buildDigest(List<Article> articles);
@Override
public String toString() {
 return name + " (" + plan + ")";
}
}
class FreeSubscriber extends Subscriber {
private int articleLimit = 3;
public FreeSubscriber(String id, String name, String email, List<String> preferences) {
 super(id, name, email, preferences, "Free");
}
@Override
public List<Article> buildDigest(List<Article> articles) {
3
 List<Article> filtered = new ArrayList<>();
 for (Article a : articles) {
 if (getPreferences().contains(a.getCategory())) {
 filtered.add(a);
 }
 }
 return filtered.size() > articleLimit ? filtered.subList(0, articleLimit) : filtered;
}
}
class PaidSubscriber extends Subscriber {
private int articleLimit = 10;
public PaidSubscriber(String id, String name, String email, List<String> preferences) {
 super(id, name, email, preferences, "Paid");
}
@Override
public List<Article> buildDigest(List<Article> articles) {
 List<Article> filtered = new ArrayList<>();
 for (Article a : articles) {
 if (getPreferences().contains(a.getCategory())) {
 filtered.add(a);
 }
 }
 return filtered.size() > articleLimit ? filtered.subList(0, articleLimit) : filtered;
}
}
class Source {
private String sourceId;
private String name;
private String category;
private double trustScore;
4
public Source(String sourceId, String name, String category, double trustScore) {
 this.sourceId = sourceId;
 this.name = name;
 this.category = category;
 this.trustScore = trustScore;
}
public String getSourceId() { return sourceId; }
public String getName() { return name; }
public String getCategory() { return category; }
public double getTrustScore() { return trustScore; }
public void setTrustScore(double trustScore) { this.trustScore = trustScore; }
@Override
public String toString() {
 return name + " [" + category + "] Trust: " + trustScore;
}
}
class Article {
private String articleId;
private String title;
private String category;
private String publisher;
private Date publishTime;
public Article(String articleId, String title, String category, String publisher, Date publishTime) {
 this.articleId = articleId;
 this.title = title;
 this.category = category;
 this.publisher = publisher;
 this.publishTime = publishTime;
}
public String getArticleId() { return articleId; }
5
public String getTitle() { return title; }
public String getCategory() { return category; }
public String getPublisher() { return publisher; }
public Date getPublishTime() { return publishTime; }
@Override
public String toString() {
 return "[" + category + "] " + title + " - " + publisher + " (" + publishTime + ")";
}
}
class NewsService {
private List<Source> sources = new ArrayList<>();
private List<Article> articles = new ArrayList<>();
public void addSource(Source s) {
 sources.add(s);
}
public void fetchArticles() {
 articles.add(new Article("A1", "Tech Advances 2025", "Tech", "TechTimes", new Date()));
 articles.add(new Article("A2", "Olympics 2025", "Sports", "SportsDaily", new Date()));
 articles.add(new Article("A3", "AI in Healthcare", "Tech", "HealthTech", new Date()));
 articles.add(new Article("A4", "Cricket World Cup", "Sports", "CricketNews", new Date()));
}
public List<Article> filter(String category) {
 List<Article> result = new ArrayList<>();
 for (Article a : articles) {
 if (a.getCategory().equalsIgnoreCase(category)) result.add(a);
 }
 return result;
}
public List<Article> filter(Date afterTime) {
 List<Article> result = new ArrayList<>();
6
 for (Article a : articles) {
 if (a.getPublishTime().after(afterTime)) result.add(a);
 }
 return result;
}
public List<Article> filterByKeyword(String keyword) {
 List<Article> result = new ArrayList<>();
 for (Article a : articles) {
 if (a.getTitle().toLowerCase().contains(keyword.toLowerCase())) result.add(a);
 }
 return result;
}
public List<Article> getAllArticles() {
 return articles;
}
public void trustReport() {
 System.out.println("\n--- Source Trust Report ---");
 for (Source s : sources) {
 System.out.println(s);
 }
}
}
public class Project {
public static void main(String[] args) {
 NewsService service = new NewsService();
 service.addSource(new Source("S1", "TechTimes", "Tech", 4.5));
 service.addSource(new Source("S2", "SportsDaily", "Sports", 4.2));
 service.fetchArticles();
 List<Subscriber> subscribers = new ArrayList<>();
 subscribers.add(new FreeSubscriber("U1", "Alice", "alice@mail.com", Arrays.asList("Tech")));
7
 subscribers.add(new PaidSubscriber("U2", "Bob", "bob@mail.com", Arrays.asList("Tech", 
"Sports")));
 for (Subscriber sub : subscribers) {
 System.out.println("\nDigest for " + sub + ":");
 List<Article> digest = sub.buildDigest(service.getAllArticles());
 for (Article a : digest) {
 System.out.println(a);
 }
 }
 service.trustReport();
}
}
