# Menu-b-o-H-ng
Menu-Bao-Hung-v4
final AlertDialog menuDialog = new AlertDialog.Builder(MainActivity.this).create();
LinearLayout menuLayout = new LinearLayout(MainActivity.this);
menuLayout.setOrientation(LinearLayout.VERTICAL);
menuLayout.setBackgroundColor(Color.parseColor("#1A1A2E")); // Nền tối huyền bí
menuLayout.setPadding(40, 40, 40, 40);

// Tiêu đề Menu Bảo Hưng v4
TextView txtTitle = new TextView(MainActivity.this);
txtTitle.setText("🔥 BẢO HƯNG MENU FF V4 🔥");
txtTitle.setTextSize(22);
txtTitle.setTypeface(null, Typeface.BOLD);
txtTitle.setTextColor(Color.parseColor("#FFDF00")); // Chữ màu vàng gold
txtTitle.setGravity(Gravity.CENTER);
txtTitle.setPadding(0, 0, 0, 30);
menuLayout.addView(txtTitle);

// Hàm tiện ích tạo nhanh các Switch tính năng
autoAddSwitch(menuLayout, "🎯 AIMBOT AUTOMATIC", "#E91E63");
autoAddSwitch(menuLayout, "👁️ ĐỊNH VỊ VÒNG / ESP", "#9C27B0");
autoAddSwitch(menuLayout, "⚡ SPEED RUN (CHẠY NHANH)", "#00BCD4");
autoAddSwitch(menuLayout, "✈️ FLY HACK (BAY)", "#4CAF50");
autoAddSwitch(menuLayout, "🔄 SPIN BOT 360", "#FF9800");

// Nút Đóng Menu
Button btnClose = new Button(MainActivity.this);
btnClose.setText("ĐÓNG MENU");
btnClose.setBackgroundColor(Color.RED);
btnClose.setTextColor(Color.WHITE);
btnClose.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        menuDialog.dismiss();
    }
});
menuLayout.addView(btnClose);

menuDialog.setView(menuLayout);
menuDialog.show();
