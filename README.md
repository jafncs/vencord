:root {
  /* Set your image URL here */
  --background-image: url("https://i.pinimg.com/564x/2b/9d/9c/2b9d9cde8a5ff7a1440661ee7dc85a19.jpg");
  --background-size: cover;
  --background-position: center center;
  --background-attachment: fixed;
  
  /* Optional: transparency for different parts */
  --sides-transparency: 0.8;
  --chat-transparency: 0.9;
}

/* This is a common class used in Vencord themes to target the main background */
.appMount-0NzYmj {
  background-image: var(--background-image);
  background-size: var(--background-size);
  background-position: var(--background-position);
  background-attachment: var(--background-attachment);
}

/* If you want to apply it to direct message (DM) background (some themes let you) */
:root {
  --dms-background-image-url: url("https://i.pinimg.com/564x/2b/9d/9c/2b9d9cde8a5ff7a1440661ee7dc85a19.jpg");
  --dms-background-image-size: cover;
}
