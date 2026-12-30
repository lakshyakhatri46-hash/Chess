name: Build chess APK
on: [push, workflow_dispatch]
permissions:
  contents: write
jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - name: Compile Stockfish 19 for Android
        run: |
          git clone --depth 1 -b sf_19 https://github.com/official-stockfish/Stockfish sf
          export PATH=$ANDROID_NDK_LATEST_HOME/toolchains/llvm/prebuilt/linux-x86_64/bin:$PATH
          make -C sf/src -j4 build ARCH=armv8 COMP=ndk
          mkdir -p lib/arm64-v8a
          cp sf/src/stockfish lib/arm64-v8a/libstockfish.so
      - name: Build the app
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          cat > AndroidManifest.xml <<'EOF'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android" package="app.chess" android:versionCode="1" android:versionName="1.0">
            <application android:label="Offline Chess" android:extractNativeLibs="true" android:theme="@android:style/Theme.Material.NoActionBar">
              <activity android:name=".Main" android:exported="true" android:screenOrientation="portrait">
                <intent-filter>
                  <action android:name="android.intent.action.MAIN"/>
                  <category android:name="android.intent.category.LAUNCHER"/>
                </intent-filter>
              </activity>
            </application>
          </manifest>
          EOF
          cat > Main.java <<'EOF'
          package app.chess;

          import android.app.Activity;
          import android.os.Bundle;
          import android.graphics.Color;
          import android.util.TypedValue;
          import android.view.Gravity;
          import android.widget.*;
          import java.io.*;
          import java.util.*;
          import java.util.concurrent.*;

          public class Main extends Activity {
            static final String NAMES = "PNBRQK";
            static final String[] WORDS = {"pawn", "knight", "bishop", "rook", "queen", "king"};
            static final String[] ICONS = {"\u265F\uFE0E", "\u265E", "\u265D", "\u265C", "\u265B", "\u265A"};
            final ExecutorService worker = Executors.newSingleThreadExecutor();
            final List<String> moves = new ArrayList<>();
            final TextView[] cells = new TextView[64];
            final char[] board = new char[64];
            List<String> legal = new ArrayList<>();
            boolean black, busy, check;
            int elo = 1400, from = -1;
            BufferedReader in;
            PrintWriter out;
            TextView say, level;
            EditText box;

            interface Job { void go() throws Exception; }

            @Override public void onCreate(Bundle state) {
              super.onCreate(state);
              LinearLayout root = new LinearLayout(this);
              root.setOrientation(LinearLayout.VERTICAL);
              root.setPadding(16, 16, 16, 16);
              root.setBackgroundColor(0xFF1E2A33);
              say = label(root, 22);
              int size = (getResources().getDisplayMetrics().widthPixels - 32) / 8;
              for (int r = 0; r < 8; r++) {
                LinearLayout row = new LinearLayout(this);
                row.setGravity(Gravity.CENTER);
                for (int c = 0; c < 8; c++) {
                  final int i = r * 8 + c;
                  cells[i] = new TextView(this);
                  cells[i].setGravity(Gravity.CENTER);
                  cells[i].setTextSize(TypedValue.COMPLEX_UNIT_PX, size * 0.7f);
                  cells[i].setOnClickListener(v -> tap(square(i)));
                  row.addView(cells[i], size, size);
                }
                root.addView(row);
              }
              LinearLayout entry = new LinearLayout(this);
              box = new EditText(this);
              box.setHint("Tap the board or type: e4, Nf3");
              box.setSingleLine();
              entry.addView(box, new LinearLayout.LayoutParams(0, -2, 1));
              button(entry, "Play", () -> typed());
              root.addView(entry);
              level = label(root, 16);
              SeekBar bar = new SeekBar(this);
              bar.setMax(3190 - 1320);
              bar.setProgress(elo - 1320);
              bar.setOnSeekBarChangeListener(new SeekBar.OnSeekBarChangeListener() {
                public void onProgressChanged(SeekBar s, int p, boolean u) { elo = 1320 + p; showLevel(); }
                public void onStartTrackingTouch(SeekBar s) {}
                public void onStopTrackingTouch(SeekBar s) {}
              });
              root.addView(bar, -1, -2);
              LinearLayout bottom = new LinearLayout(this);
              button(bottom, "New: White", () -> restart(false));
              button(bottom, "New: Black", () -> restart(true));
              button(bottom, "Undo", () -> undo());
              root.addView(bottom);
              ScrollView scroll = new ScrollView(this);
              scroll.addView(root);
              setContentView(scroll);
              showLevel();
              run(() -> {
                Process p = new ProcessBuilder(getApplicationInfo().nativeLibraryDir + "/libstockfish.so").redirectErrorStream(true).start();
                in = new BufferedReader(new InputStreamReader(p.getInputStream()));
                out = new PrintWriter(p.getOutputStream(), true);
                out.println("uci");
                until("uciok");
                sync();
                show("Your move");
              });
            }

            TextView label(LinearLayout parent, int sp) {
              TextView t = new TextView(this);
              t.setTextSize(sp);
              t.setTextColor(Color.WHITE);
              t.setPadding(0, 8, 0, 8);
              parent.addView(t);
              return t;
            }

            void button(LinearLayout row, String text, Runnable action) {
              Button b = new Button(this);
              b.setText(text);
              b.setAllCaps(false);
              b.setOnClickListener(v -> { if (!busy) action.run(); });
              row.addView(b);
            }

            void showLevel() { level.setText(elo >= 3190 ? "Level: full strength" : "Level: " + elo + " Elo"); }

            void show(String s) { runOnUiThread(() -> say.setText(s)); }

            void run(Job job) {
              busy = true;
              worker.execute(() -> {
                try { job.go(); runOnUiThread(() -> busy = false); }
                catch (Exception e) { show("Engine error: " + e.getMessage()); }
              });
            }

            String until(String prefix) throws IOException {
              String line;
              while ((line = in.readLine()) != null) if (line.startsWith(prefix)) return line;
              throw new IOException("engine stopped");
            }

            void sync() throws IOException {
              out.println("position startpos" + (moves.isEmpty() ? "" : " moves " + String.join(" ", moves)));
              out.println("d");
              String fen = until("Fen: ").substring(5);
              check = until("Checkers:").substring(9).trim().length() > 0;
              char[] next = new char[64];
              int r = 7, f = 0;
              for (char ch : fen.split(" ")[0].toCharArray()) {
                if (ch == '/') { r--; f = 0; }
                else if (Character.isDigit(ch)) f += ch - '0';
                else next[r * 8 + f++] = ch;
              }
              out.println("go perft 1");
              List<String> list = new ArrayList<>();
              String line;
              while (!(line = until("")).startsWith("Nodes searched"))
                if (line.matches("[a-h][1-8][a-h][1-8][qrbn]?: \\d+")) list.add(line.split(":")[0]);
              System.arraycopy(next, 0, board, 0, 64);
              legal = list;
              runOnUiThread(() -> draw());
            }

            void reply() throws IOException {
              sync();
              if (legal.isEmpty()) { show(check ? "Checkmate. You win!" : "Stalemate. Draw."); return; }
              boolean full = elo >= 3190;
              out.println("setoption name UCI_LimitStrength value " + !full);
              if (!full) out.println("setoption name UCI_Elo value " + elo);
              out.println("go movetime 1000");
              String best = until("bestmove").split(" ")[1];
              String text = words(best);
              moves.add(best);
              sync();
              if (legal.isEmpty()) text += check ? ". Checkmate." : ". Stalemate.";
              else if (check) text += ". Check!";
              show(text);
            }

            void restart(boolean asBlack) {
              black = asBlack;
              moves.clear();
              from = -1;
              run(() -> {
                out.println("ucinewgame");
                if (black) reply();
                else { sync(); show("Your move"); }
              });
            }

            void undo() {
              int mine = black ? 1 : 0;
              if (moves.size() <= mine) return;
              do moves.remove(moves.size() - 1); while (moves.size() % 2 != mine);
              from = -1;
              run(() -> { sync(); show("Your move"); });
            }

            int square(int i) {
              int r = i / 8, c = i % 8;
              return black ? r * 8 + 7 - c : (7 - r) * 8 + c;
            }

            static String name(int s) { return "" + (char) ('a' + s % 8) + (s / 8 + 1); }

            static int index(String m, int k) { return (m.charAt(k + 1) - '1') * 8 + m.charAt(k) - 'a'; }

            void draw() {
              for (int i = 0; i < 64; i++) {
                int s = square(i);
                char p = board[s];
                boolean white = Character.isUpperCase(p);
                cells[i].setText(p == 0 ? "" : ICONS[NAMES.indexOf(Character.toUpperCase(p))]);
                cells[i].setTextColor(white ? Color.WHITE : Color.BLACK);
                cells[i].setShadowLayer(3, 0, 0, white ? Color.BLACK : Color.WHITE);
                cells[i].setBackgroundColor(s == from ? 0xFFF2C14E : (s / 8 + s % 8) % 2 == 0 ? 0xFF5B7C99 : 0xFFB9C7D4);
              }
            }

            void tap(int s) {
              if (busy) return;
              if (from >= 0) {
                String move = name(from) + name(s);
                for (String m : legal)
                  if (m.equals(move) || m.equals(move + "q")) { from = -1; play(m); return; }
              }
              from = s;
              draw();
            }

            void play(String m) {
              say.setText("You: " + words(m) + ". Thinking...");
              moves.add(m);
              from = -1;
              box.setText("");
              run(() -> reply());
            }

            String words(String m) {
              int a = index(m, 0), b = index(m, 2);
              int k = NAMES.indexOf(Character.toUpperCase(board[a]));
              if (k == 5 && Math.abs(b % 8 - a % 8) == 2) return b > a ? "castles kingside" : "castles queenside";
              boolean takes = board[b] != 0 || (k == 0 && a % 8 != b % 8);
              String s = k == 0 ? (takes ? name(a).charAt(0) + " pawn takes " : "") : WORDS[k] + (takes ? " takes " : " ");
              s += name(b);
              if (m.length() == 5) s += ", promotes to " + WORDS["pnbrqk".indexOf(m.charAt(4))];
              return s + " (" + name(a) + " to " + name(b) + ")";
            }

            static String clean(String s) {
              s = s.trim().replaceAll("(?i)castles?", "").trim();
              if (s.matches("(?i)king ?side|short")) return "OO";
              if (s.matches("(?i)queen ?side|long")) return "OOO";
              String[] w = {"(?i)knight", "(?i)bishop", "(?i)rook", "(?i)queen", "(?i)king"};
              for (int i = 0; i < 5; i++) s = s.replaceAll(w[i], "NBRQK".substring(i, i + 1));
              return s.replaceAll("(?i)pawn|takes|to|promotes|[x+#=,\\s-]", "").replace('0', 'O');
            }

            List<String> spellings(String m) {
              int a = index(m, 0), b = index(m, 2);
              String f = m.substring(0, 2), t = m.substring(2, 4);
              String q = m.substring(4).toUpperCase();
              char p = Character.toUpperCase(board[a]);
              List<String> starts = new ArrayList<>();
              if (p == 'P') starts.add(a % 8 == b % 8 ? "" : f.substring(0, 1));
              else for (String d : new String[]{"", f.substring(0, 1), f.substring(1), f}) starts.add(p + d);
              starts.add(f);
              List<String> all = new ArrayList<>();
              for (String s : starts) {
                all.add(s + t + q);
                if (q.equals("Q")) all.add(s + t);
              }
              if (p == 'K' && Math.abs(b % 8 - a % 8) == 2) all.add(b > a ? "OO" : "OOO");
              return all;
            }

            void typed() {
              String t = clean(box.getText().toString());
              Set<String> hits = new LinkedHashSet<>();
              for (boolean exact : new boolean[]{true, false}) {
                for (String m : legal)
                  for (String c : spellings(m))
                    if (exact ? c.equals(t) : c.equalsIgnoreCase(t)) hits.add(m);
                if (!hits.isEmpty()) break;
              }
              if (hits.size() == 1) play(hits.iterator().next());
              else if (hits.isEmpty()) say.setText("Not a legal move. Try again.");
              else say.setText("More than one piece can do that. Type both squares, like " + hits.iterator().next());
            }
          }
          EOF
          BT=$(ls -d $ANDROID_HOME/build-tools/* | sort -V | tail -1)
          AJ=$(ls -d $ANDROID_HOME/platforms/android-* | sort -V | tail -1)/android.jar
          javac -source 8 -target 8 -classpath $AJ -d obj Main.java
          $BT/d8 --lib $AJ --min-api 26 --output . obj/app/chess/*.class
          $BT/aapt2 link -o base.apk --manifest AndroidManifest.xml -I $AJ --min-sdk-version 26 --target-sdk-version 34
          zip -qr base.apk classes.dex lib
          $BT/zipalign -f -p 4 base.apk aligned.apk
          keytool -genkeypair -keystore k.p12 -storepass android -alias a -keyalg RSA -validity 10000 -dname CN=chess
          $BT/apksigner sign --ks k.p12 --ks-pass pass:android --out chess.apk aligned.apk
          gh release create v$GITHUB_RUN_NUMBER chess.apk -R $GITHUB_REPOSITORY -t "Offline Chess" -n "Install chess.apk"
