# Pj1
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ระบบบันทึกผลงานโรงเรียนยโสธรพิทยาคม</title>

<style>
body{
  font-family:sans-serif;
  margin:0;
  background:linear-gradient(135deg,#f5d0ff,#ffd6e7);
}
header,footer{
  text-align:center;
  padding:15px;
  color:white;
  background:linear-gradient(90deg,#a855f7,#f43f5e);
}
.container{
  max-width:700px;
  margin:30px auto;
  background:white;
  padding:25px;
  border-radius:15px;
  box-shadow:0 10px 30px rgba(0,0,0,0.2);
}
input,select,textarea{
  width:100%;
  padding:10px;
  margin:8px 0;
  border-radius:8px;
  border:1px solid #ddd;
}
button{
  background:#a855f7;
  color:white;
  padding:10px;
  border:none;
  border-radius:8px;
  cursor:pointer;
}
button:hover{ background:#9333ea; }

#overlay{
  display:none;
  position:fixed;
  inset:0;
  background:rgba(0,0,0,0.5);
  color:white;
  justify-content:center;
  align-items:center;
  flex-direction:column;
}
progress{
  width:200px;
}
img.preview{
  max-width:100%;
  margin-top:10px;
}
</style>
</head>

<body>

<header>
<h2>ระบบบันทึกผลงานโรงเรียนยโสธรพิทยาคม</h2>
</header>

<div class="container">

<select id="type">
<option>ผลงานนักเรียน</option>
<option>ผลงานครู</option>
<option>ผลงานผู้บริหาร</option>
</select>

<select id="group">
<option>วิทยาศาสตร์และเทคโนโลยี</option>
<option>คณิตศาสตร์</option>
<option>ภาษาไทย</option>
<option>ภาษาต่างประเทศ</option>
<option>สังคมศึกษา ศาสนาและวัฒนธรรม</option>
<option>การงานอาชีพ</option>
<option>ศิลปะ</option>
<option>สุขศึกษาและพลศึกษา</option>
<option>กิจกรรมพัฒนาผู้เรียน</option>
<option>ผู้บริหาร</option>
</select>

<input type="text" id="name" placeholder="ชื่อ-นามสกุล">
<input type="text" id="work" placeholder="ชื่อผลงาน">
<input type="text" id="org" placeholder="หน่วยงานที่จัด">
<input type="text" id="place" placeholder="สถานที่จัดงาน">
<input type="date" id="date">
<textarea id="detail" placeholder="รายละเอียดเพิ่มเติม"></textarea>

<input type="file" id="file" accept=".pdf,.jpg,.jpeg,.png,.doc,.docx,.xls,.xlsx">

<img id="preview" class="preview" style="display:none;">

<button onclick="submitForm()">ส่งข้อมูล</button>

</div>

<div id="overlay">
  <h3>กำลังบันทึกข้อมูล...</h3>
  <progress id="progress" value="0" max="100"></progress>
</div>

<footer>
Copyright © Piyapown
</footer>

<script>
const WEB_APP_URL="<<WEB_APP_URL>>";

document.getElementById("file").addEventListener("change", function(){
  const file=this.files[0];
  if(!file) return;

  if(file.size>10*1024*1024){
    alert("ไฟล์เกิน 10MB");
    this.value="";
    return;
  }

  if(file.type.startsWith("image/")){
    const reader=new FileReader();
    reader.onload=e=>{
      const img=document.getElementById("preview");
      img.src=e.target.result;
      img.style.display="block";
    };
    reader.readAsDataURL(file);
  }
});

async function submitForm(){
  const overlay=document.getElementById("overlay");
  const progress=document.getElementById("progress");
  overlay.style.display="flex";
  progress.value=20;

  const fileInput=document.getElementById("file");
  let base64="", mime="", filename="";

  if(fileInput.files.length){
    const file=fileInput.files[0];
    filename=file.name;
    mime=file.type;
    const reader=new FileReader();
    const filePromise=new Promise(resolve=>{
      reader.onload=e=>{
        base64=e.target.result.split(",")[1];
        resolve();
      };
    });
    reader.readAsDataURL(file);
    await filePromise;
  }

  progress.value=60;

  const data={
    type:type.value,
    group:group.value,
    name:name.value,
    work:work.value,
    org:org.value,
    place:place.value,
    date:date.value,
    detail:detail.value,
    filename:filename,
    mime:mime,
    file:base64
  };

  await fetch(WEB_APP_URL,{
    method:"POST",
    headers:{"Content-Type":"text/plain"},
    body:JSON.stringify(data)
  });

  progress.value=100;
  alert("ส่งข้อมูลสำเร็จ");
  overlay.style.display="none";
}
</script>

</body>
</html>
