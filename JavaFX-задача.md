`import javafx.application.Application;
import javafx.scene.Group;
import javafx.scene.Scene;
import javafx.scene.canvas.Canvas;
import javafx.scene.canvas.GraphicsContext;
import javafx.scene.image.Image;
import javafx.stage.Stage;

public class MainApp extends Application {
    @Override
    public void start(Stage primaryStage) throws Exception {
        Thread mainTread = Thread.currentThread();
        Canvas canvas2 = new Canvas(300, 250);
        canvas2.getGraphicsContext2D().drawImage(new Image("http://icons.iconarchive.com/icons/uiconstock/flat-halloween/128/Halloween-Bat-icon.png"), 0, 0);
        Canvas canvas = new Canvas(300, 250);
        GraphicsContext context = canvas.getGraphicsContext2D();
        context.drawImage(new Image("http://icons.iconarchive.com/icons/uiconstock/flat-halloween/128/Halloween-Bat-icon.png"), 0, 0);
        Group root = new Group(canvas2);
        root.getChildren().addAll(canvas);
        Scene scene = new Scene(root);
        Stage stage = new Stage();
        stage.setScene(scene);
        stage.setTitle("First Application");
        stage.setWidth(300);
        stage.setHeight(250);
        stage.show();

        new Thread(() -> {
            for (int i = 0; i < 10; i++) {
                if (!mainTread.isAlive()) {break;}
                System.out.println(i);
                context.clearRect(0, 0, 300, 250);
              //  context.drawImage(new Image("http://icons.iconarchive.com/icons/uiconstock/flat-halloween/128/Halloween-Bat-icon.png"), 0, 0);
                context.strokeOval(i*10, i*10, 20, 20);
                try {
                    Thread.sleep(600);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
        }).start();
    }

    public static void main(String[] args) {
        Application.launch(args);
    }
}
`