<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Detra Hair Cosmetics — Faça seu Pedido</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<style>
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;500;600;700;800;900&family=Playfair+Display:wght@400;700&display=swap');
:root{
  --gold:#C9A84C;--gl:#E8C96A;--gd:#9A7A30;
  --black:#0A0A0A;--dark:#111;--white:#FFF;
  --gray:#888;--grayl:#CCC;--red:#E53935;--green:#43A047;
}
*{margin:0;padding:0;box-sizing:border-box;}
body{font-family:'Montserrat',sans-serif;background:var(--black);color:var(--white);min-height:100vh;overflow-x:hidden;}
.screen{display:none;min-height:100vh;}
.screen.active{display:flex;}

/* LANDING */
#sl{flex-direction:column;align-items:center;justify-content:center;padding:20px;
  background:linear-gradient(135deg,#0A0A0A 0%,#1A1208 50%,#0A0A0A 100%);position:relative;overflow:hidden;}
#sl::before{content:'';position:absolute;inset:0;
  background:radial-gradient(ellipse at 20% 30%,rgba(201,168,76,.2) 0%,transparent 55%),
             radial-gradient(ellipse at 80% 70%,rgba(201,168,76,.13) 0%,transparent 55%);pointer-events:none;}
.lbox{position:relative;z-index:1;text-align:center;max-width:500px;width:100%;
  background:linear-gradient(145deg,rgba(255,255,255,.04),rgba(201,168,76,.06));
  border:1px solid rgba(201,168,76,.4);border-radius:28px;padding:52px 40px;
  backdrop-filter:blur(20px);box-shadow:0 0 80px rgba(201,168,76,.12),0 20px 60px rgba(0,0,0,.6);}
.lion{width:88px;height:88px;background:linear-gradient(135deg,var(--gl),var(--gd));
  border-radius:50%;display:flex;align-items:center;justify-content:center;
  margin:0 auto 18px;font-size:36px;box-shadow:0 0 40px rgba(201,168,76,.45);}
.lbrand{font-family:'Playfair Display',serif;font-size:38px;letter-spacing:5px;
  background:linear-gradient(135deg,var(--gl),var(--gold),var(--gd));
  -webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;}
.lsub{font-size:10px;letter-spacing:5px;text-transform:uppercase;color:var(--gray);margin-bottom:6px;}
.ltag{font-size:19px;font-weight:300;color:rgba(255,255,255,.75);margin:22px 0 10px;line-height:1.5;}
.ltag strong{color:var(--gl);font-weight:800;display:block;font-size:22px;}
.ldiv{height:1px;background:linear-gradient(90deg,transparent,rgba(201,168,76,.5),transparent);margin:24px 0;}
.lbtns{display:flex;flex-direction:column;gap:13px;}
.bg{width:100%;padding:16px;background:linear-gradient(135deg,var(--gl),var(--gold),var(--gd));
  border:none;border-radius:14px;color:var(--black);font-family:'Montserrat',sans-serif;
  font-size:15px;font-weight:800;letter-spacing:2px;text-transform:uppercase;cursor:pointer;
  transition:all .3s;box-shadow:0 4px 20px rgba(201,168,76,.35);}
.bg:hover{transform:translateY(-2px);box-shadow:0 8px 30px rgba(201,168,76,.55);}
.bo{width:100%;padding:14px;background:transparent;border:1px solid rgba(201,168,76,.45);
  border-radius:14px;color:var(--gl);font-family:'Montserrat',sans-serif;
  font-size:14px;font-weight:600;letter-spacing:1px;cursor:pointer;transition:all .3s;}
.bo:hover{background:rgba(201,168,76,.08);border-color:var(--gold);}
.linfo{margin-top:26px;font-size:11px;color:var(--gray);line-height:2.2;}
.linfo a{color:var(--gold);text-decoration:none;}

/* FORM */
#sf{flex-direction:column;align-items:center;justify-content:center;padding:20px;overflow-y:auto;
  background:linear-gradient(135deg,#0A0A0A,#1A1208,#0A0A0A);}
.fwrap{background:linear-gradient(145deg,rgba(255,255,255,.04),rgba(201,168,76,.05));
  border:1px solid rgba(201,168,76,.3);border-radius:24px;padding:40px;
  width:100%;max-width:640px;backdrop-filter:blur(20px);
  box-shadow:0 0 60px rgba(201,168,76,.1),0 20px 60px rgba(0,0,0,.5);}
.ftit{font-family:'Playfair Display',serif;font-size:26px;
  background:linear-gradient(135deg,var(--gl),var(--gold));
  -webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;
  letter-spacing:2px;text-align:center;margin-bottom:6px;}
.fsub{text-align:center;color:var(--gray);font-size:13px;margin-bottom:28px;}
.sec{font-size:10px;letter-spacing:3px;text-transform:uppercase;color:var(--gold);
  margin:22px 0 13px;padding-bottom:8px;border-bottom:1px solid rgba(201,168,76,.2);}
.fg{display:flex;flex-direction:column;gap:6px;}
.fg label{font-size:10px;font-weight:700;letter-spacing:1px;text-transform:uppercase;color:var(--grayl);}
.fg input,.fg select{background:rgba(255,255,255,.05);border:1px solid rgba(201,168,76,.2);
  border-radius:10px;padding:12px 16px;color:var(--white);font-family:'Montserrat',sans-serif;
  font-size:14px;transition:all .3s;outline:none;}
.fg input:focus,.fg select:focus{border-color:var(--gold);background:rgba(201,168,76,.08);
  box-shadow:0 0 0 3px rgba(201,168,76,.1);}
.fg select option{background:#1a1a1a;}
.g2{display:grid;grid-template-columns:1fr 1fr;gap:14px;}
.g1{display:grid;grid-template-columns:1fr;gap:14px;}
.bback{background:none;border:none;color:var(--gray);font-family:'Montserrat',sans-serif;
  font-size:13px;cursor:pointer;margin-bottom:16px;transition:color .2s;display:flex;align-items:center;gap:6px;}
.bback:hover{color:var(--gold);}

/* HEADER */
#sm{flex-direction:column;}
.hdr{background:linear-gradient(90deg,#0A0A0A,#1A1208,#0A0A0A);
  border-bottom:1px solid rgba(201,168,76,.3);padding:0 22px;
  display:flex;align-items:center;justify-content:space-between;
  height:66px;position:sticky;top:0;z-index:200;box-shadow:0 4px 20px rgba(0,0,0,.5);}
.hlogo{display:flex;align-items:center;gap:11px;}
.hdot{width:40px;height:40px;background:linear-gradient(135deg,var(--gold),var(--gd));
  border-radius:50%;display:flex;align-items:center;justify-content:center;
  font-size:16px;box-shadow:0 0 15px rgba(201,168,76,.4);}
.hbrand{font-family:'Playfair Display',serif;font-size:18px;
  background:linear-gradient(135deg,var(--gl),var(--gold));
  -webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;letter-spacing:2px;}
.hnav{display:flex;gap:7px;}
.nb{background:rgba(201,168,76,.1);border:1px solid rgba(201,168,76,.3);border-radius:10px;
  padding:7px 15px;color:var(--gold);font-family:'Montserrat',sans-serif;
  font-size:11px;font-weight:700;letter-spacing:1px;text-transform:uppercase;cursor:pointer;transition:all .3s;}
.nb:hover,.nb.act{background:linear-gradient(135deg,var(--gold),var(--gd));
  color:var(--black);border-color:transparent;}
.hcli{font-size:12px;text-align:right;}
.hcli .cn{color:var(--gl);font-weight:700;}
.hcli .ct{color:var(--gray);font-size:10px;}

/* LAYOUT */
.lay{display:flex;flex:1;height:calc(100vh - 66px);}
.pl{flex:1;padding:18px;overflow-y:auto;display:flex;flex-direction:column;gap:15px;}
.pr{width:340px;background:rgba(255,255,255,.02);
  border-left:1px solid rgba(201,168,76,.2);display:flex;flex-direction:column;overflow:hidden;}

/* SEARCH */
.sbox{position:relative;}
.sbox input{width:100%;padding:14px 18px 14px 48px;
  background:rgba(255,255,255,.05);border:1px solid rgba(201,168,76,.3);
  border-radius:14px;color:var(--white);font-family:'Montserrat',sans-serif;
  font-size:15px;outline:none;transition:all .3s;}
.sbox input:focus{border-color:var(--gold);background:rgba(201,168,76,.06);}
.sbox .si{position:absolute;left:16px;top:50%;transform:translateY(-50%);font-size:18px;}

/* SPOTLIGHT */
.spot{background:linear-gradient(145deg,rgba(255,255,255,.04),rgba(201,168,76,.06));
  border:1px solid rgba(201,168,76,.25);border-radius:20px;overflow:hidden;
  display:none;animation:up .4s ease;}
.spot.vis{display:flex;}
@keyframes up{from{opacity:0;transform:translateY(20px)}to{opacity:1;transform:translateY(0)}}
.spimg{width:200px;min-height:200px;flex-shrink:0;
  background:linear-gradient(135deg,#1a1208,#111);
  display:flex;align-items:center;justify-content:center;overflow:hidden;}
.spimg img{width:100%;height:100%;object-fit:contain;padding:12px;}
.spph{text-align:center;padding:14px;}
.spph .pi{font-size:52px;display:block;margin-bottom:8px;}
.spph .pc{background:rgba(201,168,76,.2);border:1px solid rgba(201,168,76,.4);
  border-radius:8px;padding:3px 10px;font-size:11px;color:var(--gold);font-weight:700;letter-spacing:1px;}
.spin{flex:1;padding:20px;display:flex;flex-direction:column;justify-content:space-between;}
.spln{font-size:10px;letter-spacing:3px;text-transform:uppercase;color:var(--gold);margin-bottom:3px;}
.spnm{font-family:'Playfair Display',serif;font-size:19px;font-weight:700;line-height:1.3;margin-bottom:13px;}
.spgr{display:grid;grid-template-columns:1fr 1fr;gap:9px;margin-bottom:14px;}
.dc{background:rgba(0,0,0,.35);border:1px solid rgba(201,168,76,.15);border-radius:11px;padding:9px 13px;text-align:center;}
.dc .dl{font-size:9px;letter-spacing:2px;text-transform:uppercase;color:var(--gray);margin-bottom:3px;}
.dc .dv{font-size:16px;font-weight:700;color:var(--gl);}
.dc .dv.pr{color:#4CAF50;font-size:18px;}
.spac{display:flex;gap:9px;align-items:center;}
.qty{display:flex;align-items:center;background:rgba(0,0,0,.4);border:1px solid rgba(201,168,76,.3);border-radius:10px;overflow:hidden;}
.qb{width:36px;height:40px;background:transparent;border:none;color:var(--gold);font-size:17px;font-weight:700;cursor:pointer;}
.qb:hover{background:rgba(201,168,76,.15);}
.qi{width:52px;height:40px;background:transparent;border:none;
  border-left:1px solid rgba(201,168,76,.2);border-right:1px solid rgba(201,168,76,.2);
  color:var(--white);font-family:'Montserrat',sans-serif;font-size:15px;font-weight:700;text-align:center;outline:none;}
.badd{flex:1;padding:10px 14px;
  background:linear-gradient(135deg,var(--gl),var(--gold),var(--gd));
  border:none;border-radius:10px;color:var(--black);font-family:'Montserrat',sans-serif;
  font-size:12px;font-weight:800;letter-spacing:1.5px;text-transform:uppercase;cursor:pointer;
  transition:all .3s;box-shadow:0 4px 15px rgba(201,168,76,.3);}
.badd:hover{transform:translateY(-2px);}

/* RESULTS */
.res{display:none;}
.res.vis{display:block;}
.rt{font-size:10px;letter-spacing:3px;text-transform:uppercase;color:var(--gray);margin-bottom:10px;}
.rgrid{display:grid;grid-template-columns:repeat(auto-fill,minmax(185px,1fr));gap:10px;}
.rc{background:rgba(255,255,255,.03);border:1px solid rgba(201,168,76,.15);
  border-radius:12px;padding:13px;cursor:pointer;transition:all .3s;}
.rc:hover{border-color:var(--gold);background:rgba(201,168,76,.06);transform:translateY(-2px);}
.rco{font-size:9px;color:var(--gold);letter-spacing:2px;margin-bottom:3px;}
.rnm{font-size:12px;font-weight:600;line-height:1.3;margin-bottom:6px;}
.rpr{font-size:14px;font-weight:700;color:#4CAF50;}

/* WELCOME */
.wlc{flex:1;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:40px;gap:12px;}
.wlc .wi{font-size:68px;opacity:.22;}
.wlc h2{font-size:20px;color:var(--gray);font-weight:300;}
.wlc p{color:var(--gray);font-size:13px;opacity:.6;}

/* CART */
.chd{padding:16px 18px 13px;border-bottom:1px solid rgba(201,168,76,.15);display:flex;align-items:center;justify-content:space-between;}
.chd h3{font-size:11px;letter-spacing:3px;text-transform:uppercase;color:var(--gold);}
.ccnt{background:var(--gold);color:var(--black);border-radius:20px;padding:2px 10px;font-size:11px;font-weight:700;}
.citems{flex:1;overflow-y:auto;padding:13px;display:flex;flex-direction:column;gap:8px;}
.ci{background:rgba(255,255,255,.03);border:1px solid rgba(201,168,76,.12);
  border-radius:10px;padding:10px 12px;display:flex;align-items:center;gap:9px;animation:up .3s ease;}
.ci .cinfo{flex:1;min-width:0;}
.ci .ccod{font-size:9px;color:var(--gold);letter-spacing:1px;}
.ci .cnm{font-size:11px;font-weight:600;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;}
.ci .cqt{font-size:10px;color:var(--gray);}
.ci .cpr{font-size:13px;font-weight:700;color:#4CAF50;white-space:nowrap;}
.ci .crm{background:none;border:none;color:var(--gray);font-size:14px;cursor:pointer;padding:3px;border-radius:5px;transition:color .2s;}
.ci .crm:hover{color:var(--red);}
.cempty{flex:1;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:10px;opacity:.4;}
.cft{padding:16px 18px;border-top:1px solid rgba(201,168,76,.2);display:flex;flex-direction:column;gap:11px;}
.trow{display:flex;justify-content:space-between;align-items:center;}
.tlbl{font-size:11px;letter-spacing:2px;text-transform:uppercase;color:var(--gray);}
.tval{font-size:25px;font-weight:800;color:#4CAF50;}
.bfin{width:100%;padding:14px;background:linear-gradient(135deg,#43A047,#2E7D32);
  border:none;border-radius:12px;color:white;font-family:'Montserrat',sans-serif;
  font-size:13px;font-weight:800;letter-spacing:2px;text-transform:uppercase;cursor:pointer;
  transition:all .3s;box-shadow:0 4px 20px rgba(67,160,71,.3);}
.bfin:hover{transform:translateY(-2px);}
.bfin:disabled{background:rgba(255,255,255,.1);color:var(--gray);cursor:not-allowed;transform:none;box-shadow:none;}
.bclr{width:100%;padding:9px;background:transparent;border:1px solid rgba(229,57,53,.3);
  border-radius:9px;color:var(--red);font-family:'Montserrat',sans-serif;font-size:11px;font-weight:600;cursor:pointer;transition:all .3s;}
.bclr:hover{background:rgba(229,57,53,.1);}

/* MODALS */
.mo{display:none;position:fixed;inset:0;background:rgba(0,0,0,.93);z-index:1000;backdrop-filter:blur(6px);flex-direction:column;}
.mo.vis{display:flex;}
.mhd{background:linear-gradient(90deg,#0A0A0A,#1A1208);
  border-bottom:1px solid rgba(201,168,76,.3);padding:13px 20px;
  display:flex;align-items:center;justify-content:space-between;}
.mhd h2{font-family:'Playfair Display',serif;font-size:18px;
  background:linear-gradient(135deg,var(--gl),var(--gold));
  -webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;}
.mclose{background:rgba(255,255,255,.1);border:1px solid rgba(255,255,255,.2);
  border-radius:50%;width:33px;height:33px;color:white;font-size:15px;
  cursor:pointer;display:flex;align-items:center;justify-content:center;transition:all .3s;}
.mclose:hover{background:rgba(229,57,53,.3);}
.mbody{flex:1;overflow:auto;padding:18px;background:#111;display:flex;flex-direction:column;align-items:center;}

/* ZOOM CATALOG */
.zbar{display:flex;gap:9px;align-items:center;background:rgba(0,0,0,.5);
  border:1px solid rgba(201,168,76,.3);border-radius:50px;padding:6px 16px;
  position:sticky;top:0;z-index:10;width:fit-content;margin-bottom:18px;}
.zb{background:none;border:none;color:var(--gold);font-size:17px;font-weight:700;cursor:pointer;padding:3px 9px;border-radius:7px;transition:background .2s;}
.zb:hover{background:rgba(201,168,76,.15);}
.zlv{font-size:12px;color:var(--grayl);min-width:44px;text-align:center;}

/* ADMIN TABLE */
.atbl{width:100%;border-collapse:collapse;font-size:12px;}
.atbl th{padding:10px 13px;text-align:left;font-size:9px;letter-spacing:2px;text-transform:uppercase;color:var(--gold);border-bottom:1px solid rgba(201,168,76,.3);background:rgba(201,168,76,.05);white-space:nowrap;}
.atbl td{padding:8px 13px;border-bottom:1px solid rgba(255,255,255,.05);vertical-align:middle;}
.atbl tr:hover td{background:rgba(201,168,76,.04);}
.atbl input{background:rgba(255,255,255,.06);border:1px solid rgba(201,168,76,.2);border-radius:7px;padding:5px 8px;color:var(--white);font-family:'Montserrat',sans-serif;font-size:12px;width:78px;outline:none;}
.atbl input:focus{border-color:var(--gold);}
.lhdr td{background:rgba(201,168,76,.12)!important;color:var(--gold);font-size:9px;letter-spacing:3px;text-transform:uppercase;font-weight:700;padding:6px 13px;}
.bsv{padding:10px 24px;background:linear-gradient(135deg,var(--gl),var(--gold));border:none;border-radius:9px;color:var(--black);font-family:'Montserrat',sans-serif;font-size:12px;font-weight:700;cursor:pointer;}

/* TOAST */
.toast{position:fixed;bottom:26px;right:26px;padding:12px 20px;border-radius:12px;
  font-size:13px;font-weight:600;box-shadow:0 8px 30px rgba(0,0,0,.4);
  transform:translateX(200%);transition:transform .4s cubic-bezier(.34,1.56,.64,1);
  z-index:9999;max-width:300px;background:linear-gradient(135deg,#43A047,#2E7D32);color:white;}
.toast.show{transform:translateX(0);}
.toast.err{background:linear-gradient(135deg,#E53935,#B71C1C);}

/* SPINNER */
.spov{display:none;position:fixed;inset:0;background:rgba(0,0,0,.8);
  z-index:9998;align-items:center;justify-content:center;flex-direction:column;gap:16px;}
.spov.vis{display:flex;}
.spinner{width:48px;height:48px;border:3px solid rgba(201,168,76,.2);
  border-top-color:var(--gold);border-radius:50%;animation:spin 1s linear infinite;}
@keyframes spin{to{transform:rotate(360deg)}}
.stxt{color:var(--gl);font-size:14px;letter-spacing:2px;}

::-webkit-scrollbar{width:5px;}
::-webkit-scrollbar-track{background:transparent;}
::-webkit-scrollbar-thumb{background:rgba(201,168,76,.3);border-radius:3px;}

@media(max-width:768px){
  .lay{flex-direction:column;height:auto;}
  .pr{width:100%;border-left:none;border-top:1px solid rgba(201,168,76,.2);}
  .spot.vis{flex-direction:column;}
  .spimg{width:100%;height:180px;}
  .g2{grid-template-columns:1fr;}
  .fwrap{padding:24px 16px;}
  .hbrand{display:none;}
  .nb{padding:7px 10px;font-size:10px;}
}
</style>
</head>
<body>

<!-- LANDING -->
<div id="sl" class="screen active">
  <div class="lbox">
    <div class="lion">✦</div>
    <div class="lbrand">DETRA</div>
    <div class="lsub">Hair Cosmetics</div>
    <p class="ltag"><strong>Faça seu pedido aqui</strong>Produtos profissionais direto para o seu salão</p>
    <div class="ldiv"></div>
    <div class="lbtns">
      <button class="bg" onclick="goForm('novo')">✦ &nbsp;Primeiro Acesso — Cadastre‑se</button>
      <button class="bo" onclick="goForm('login')">Já tenho cadastro — Entrar</button>
    </div>
    <div class="linfo">
      <a href="https://wa.me/5532991000245" target="_blank">📱 (32) 99100‑0245</a> &nbsp;|&nbsp;
      <a href="mailto:vendas02@detracosmeticos.com.br">✉ vendas02@detracosmeticos.com.br</a><br>
      <a href="https://instagram.com/detrahaircosmeticosoficial" target="_blank">@detrahaircosmeticosoficial</a>
    </div>
  </div>
</div>

<!-- FORM -->
<div id="sf" class="screen">
  <div class="fwrap">
    <button class="bback" onclick="goScreen('sl')">← Voltar</button>
    <div id="fcad">
      <div class="ftit">Novo Cadastro</div>
      <div class="fsub">Preencha os dados para liberar o acesso aos pedidos</div>
      <div class="sec">Identificação</div>
      <div class="g2">
        <div class="fg"><label>Nome / Razão Social *</label><input id="c-nome" type="text" placeholder="Nome ou empresa"></div>
        <div class="fg"><label>CPF / CNPJ *</label><input id="c-doc" type="text" placeholder="000.000.000‑00" oninput="maskDoc(this)"></div>
      </div>
      <div class="g2" style="margin-top:13px">
        <div class="fg"><label>RG / Insc. Estadual</label><input id="c-rg" type="text" placeholder="Isento ou número"></div>
        <div class="fg"><label>Data de Nascimento</label><input id="c-nasc" type="date"></div>
      </div>
      <div class="sec">Contato</div>
      <div class="g2">
        <div class="fg"><label>WhatsApp *</label><input id="c-tel" type="text" placeholder="(00) 00000‑0000" oninput="maskTel(this)"></div>
        <div class="fg"><label>E‑mail *</label><input id="c-email" type="email" placeholder="seu@email.com"></div>
      </div>
      <div class="sec">Endereço de Entrega</div>
      <div class="g2">
        <div class="fg"><label>CEP *</label><input id="c-cep" type="text" placeholder="00000‑000" oninput="maskCep(this)" onblur="buscaCep()"></div>
        <div class="fg"><label>Estado</label><input id="c-est" type="text" placeholder="MG" maxlength="2"></div>
      </div>
      <div class="g2" style="margin-top:13px">
        <div class="fg"><label>Cidade *</label><input id="c-cid" type="text" placeholder="Sua cidade"></div>
        <div class="fg"><label>Bairro</label><input id="c-bai" type="text" placeholder="Bairro"></div>
      </div>
      <div class="g1" style="margin-top:13px">
        <div class="fg"><label>Endereço completo *</label><input id="c-end" type="text" placeholder="Rua, número, complemento"></div>
      </div>
      <div class="sec">Comercial</div>
      <div class="g2">
        <div class="fg"><label>Tipo de Estabelecimento</label>
          <select id="c-tipo">
            <option value="">Selecione…</option>
            <option>Salão de Beleza</option><option>Barbearia</option>
            <option>Distribuidora</option><option>Loja de Cosméticos</option>
            <option>Profissional Autônomo</option><option>Outro</option>
          </select>
        </div>
        <div class="fg"><label>Nome do Estabelecimento</label><input id="c-est2" type="text" placeholder="Nome do salão / loja"></div>
      </div>
      <button class="bg" style="margin-top:26px" onclick="registrar()">✦ &nbsp;Cadastrar e Acessar Pedidos</button>
      <p style="text-align:center;margin-top:14px;font-size:12px;color:var(--gray)">Já tem cadastro? <span style="color:var(--gold);cursor:pointer" onclick="goForm('login')">Clique aqui</span></p>
    </div>
    <div id="flog" style="display:none">
      <div class="ftit">Entrar</div>
      <div class="fsub">Digite seu CPF/CNPJ ou e‑mail cadastrado</div>
      <div class="g1">
        <div class="fg"><label>CPF / CNPJ ou E‑mail *</label>
          <input id="l-key" type="text" placeholder="ex: 123.456.789‑00 ou email@dominio.com" onkeydown="if(event.key==='Enter')login()">
        </div>
      </div>
      <button class="bg" style="margin-top:20px" onclick="login()">Entrar no Sistema →</button>
      <p style="text-align:center;margin-top:13px;font-size:12px;color:var(--gray)">Primeiro acesso? <span style="color:var(--gold);cursor:pointer" onclick="goForm('novo')">Cadastre‑se</span></p>
    </div>
  </div>
</div>

<!-- MAIN -->
<div id="sm" class="screen">
  <div class="hdr">
    <div class="hlogo"><div class="hdot">✦</div><span class="hbrand">DETRA Hair Cosmetics</span></div>
    <div class="hnav">
      <button class="nb act">🔍 Buscar</button>
      <button class="nb" onclick="openMo('mocat')">📖 Catálogo</button>
      <button class="nb" onclick="openMo('moadm')">⚙️ Produtos</button>
      <button class="nb" style="border-color:rgba(229,57,53,.4);color:#E57373" onclick="sair()">Sair</button>
    </div>
    <div class="hcli"><div class="cn" id="hnome">—</div><div class="ct" id="htipo">Cliente</div></div>
  </div>
  <div class="lay">
    <div class="pl">
      <div class="sbox"><span class="si">🔍</span>
        <input id="srch" type="text" placeholder="Código ou nome do produto…" oninput="buscar(this.value)" autocomplete="off">
      </div>
      <div class="spot" id="spot">
        <div class="spimg" id="spimg">
          <div class="spph"><span class="pi">🧴</span><div class="pc" id="spcod">—</div></div>
        </div>
        <div class="spin">
          <div>
            <div class="spln" id="spln">—</div>
            <div class="spnm" id="spnm">—</div>
            <div class="spgr">
              <div class="dc"><div class="dl">Embalagem</div><div class="dv" id="spemb">—</div></div>
              <div class="dc"><div class="dl">Qtd / Caixa</div><div class="dv" id="spqt">—</div></div>
              <div class="dc"><div class="dl">Preço Unit.</div><div class="dv pr" id="spunit">—</div></div>
              <div class="dc"><div class="dl">Preço Caixa</div><div class="dv pr" id="spbox">—</div></div>
            </div>
          </div>
          <div class="spac">
            <div class="qty">
              <button class="qb" onclick="chgQ(-1)">−</button>
              <input class="qi" id="qi" type="number" value="1" min="1">
              <button class="qb" onclick="chgQ(1)">+</button>
            </div>
            <button class="badd" onclick="addCart()">+ Adicionar ao Pedido</button>
          </div>
        </div>
      </div>
      <div class="res" id="res"><div class="rt">Resultados</div><div class="rgrid" id="rgrid"></div></div>
      <div class="wlc" id="wlc">
        <div class="wi">✦</div>
        <h2>Sistema de Pedidos Detra</h2>
        <p>Digite o código ou nome de um produto para começar</p>
      </div>
    </div>
    <div class="pr">
      <div class="chd"><h3>Meu Pedido</h3><span class="ccnt" id="ccnt">0</span></div>
      <div class="citems" id="citems">
        <div class="cempty"><div style="font-size:40px">🛒</div><p style="font-size:12px;color:var(--gray)">Nenhum produto ainda</p></div>
      </div>
      <div class="cft">
        <div class="trow"><span class="tlbl">Total do Pedido</span><span class="tval" id="ctotal">R$ 0,00</span></div>
        <button class="bfin" id="bfin" onclick="finalizar()" disabled>✉ &nbsp;Finalizar e Enviar Pedido</button>
        <button class="bclr" onclick="limpar()">✕ Limpar Pedido</button>
      </div>
    </div>
  </div>
</div>

<!-- MODAL CATÁLOGO -->
<div class="mo" id="mocat">
  <div class="mhd"><h2>✦ Catálogo Detra 2026</h2><button class="mclose" onclick="closeMo('mocat')">✕</button></div>
  <div class="mbody">
    <div class="zbar">
      <button class="zb" onclick="zoom(-15)">−</button>
      <span class="zlv" id="zlv">100%</span>
      <button class="zb" onclick="zoom(15)">+</button>
      <button class="zb" style="font-size:11px;margin-left:6px" onclick="zoomReset()">↺</button>
    </div>
    <iframe id="catfr" src="catalogo_detra_2026_1.pdf"
      style="width:100%;height:72vh;border:none;border-radius:8px;background:#fff;transform-origin:top center;transition:transform .3s;">
    </iframe>
    <p style="color:var(--gray);font-size:11px;margin-top:10px;opacity:.6;text-align:center">
      Use os botões para ajustar o zoom. Role o catálogo normalmente.
    </p>
  </div>
</div>

<!-- MODAL ADMIN -->
<div class="mo" id="moadm">
  <div class="mhd">
    <h2>⚙️ Gerenciar Produtos</h2>
    <div style="display:flex;gap:10px;align-items:center">
      <button class="bsv" onclick="salvarPrecos()">💾 Salvar</button>
      <button class="mclose" onclick="closeMo('moadm')">✕</button>
    </div>
  </div>
  <div class="mbody" style="padding:18px;align-items:stretch">
    <div style="overflow-x:auto;width:100%">
      <table class="atbl"><thead><tr><th>Código</th><th>Produto</th><th>Linha</th><th>Emb.</th><th>Qt/Cx</th><th>Preço Unit. R$</th></tr></thead>
      <tbody id="admbody"></tbody></table>
    </div>
  </div>
</div>

<!-- SPINNER & TOAST -->
<div class="spov" id="spov"><div class="spinner"></div><div class="stxt" id="stxt">Enviando…</div></div>
<div class="toast" id="toast"></div>

<script>
// ══════════════════════════════════════════
// CONFIGURAÇÃO — preencha após criar conta
// ══════════════════════════════════════════
const CFG = {
  backendUrl: 'https://SEU_BACKEND_URL/api/enviar', // URL do servidor Node
  emailVendas: 'vendas02@detracosmeticos.com.br'
};

// ══════════════════════════════════════════
// BANCO DE PRODUTOS COMPLETO
// ══════════════════════════════════════════
let DB = [
  // ── LINHA NATURAL LISE
  {cod:'1001',    nome:'SHAMPOO NATURAL LISE 1000 ML',                       linha:'Natural Lise',       emb:'CX 6', qt:6,  unit:25.9},
  {cod:'1204483', nome:'TRATAMENTO NATURAL LISE 1000 ML',                    linha:'Natural Lise',       emb:'CX 6', qt:6,  unit:60.9},
  {cod:'1003',    nome:'MÁSCARA CAPILAR 1000 GR',                            linha:'Natural Lise',       emb:'CX 6', qt:6,  unit:40},
  {cod:'1205040', nome:'BOTOX NATURAL 1000 GR',                              linha:'Natural Lise',       emb:'CX 6', qt:6,  unit:60.9},
  {cod:'120196',  nome:'SHAMPOO HIDRATANTE 300 ML',                          linha:'Natural Lise',       emb:'CX 12',qt:12, unit:13},
  {cod:'120195',  nome:'MÁSCARA CAPILAR 500 GR',                             linha:'Natural Lise',       emb:'CX 12',qt:12, unit:23},
  {cod:'120194',  nome:'LEAVE-IN 300 ML',                                    linha:'Natural Lise',       emb:'CX 12',qt:12, unit:15},
  // ── PLASTIC LISS
  {cod:'120127',  nome:'SHAMPOO DESMINERALIZANTE 1000 ML',                   linha:'Plastic Liss',       emb:'CX 6', qt:6,  unit:28},
  {cod:'120128',  nome:'LISOTRATT 1000 ML',                                  linha:'Plastic Liss',       emb:'CX 6', qt:6,  unit:90.9},
  {cod:'120661',  nome:'SPRAY DE COLÁGENO SILVER 200 ML',                    linha:'Plastic Liss',       emb:'CX 12',qt:12, unit:14.5},
  {cod:'7014',    nome:'BOTOX PLASTIC LISS 1000 GR',                         linha:'Plastic Liss',       emb:'CX 6', qt:6,  unit:66},
  {cod:'1208757', nome:'BOTOX PLASTIC LISS 300G DETRA',                      linha:'Plastic Liss',       emb:'CX 12',qt:12, unit:23.9},
  // ── SOSSEGA LEÃO
  {cod:'1205697', nome:'SOSSEGA LEÃO 1000 GR',                               linha:'Sossega Leão',       emb:'CX 6', qt:6,  unit:66},
  {cod:'1208756', nome:'SOSSEGA LEÃO 300 GR',                                linha:'Sossega Leão',       emb:'CX 12',qt:12, unit:23.9},
  // ── SILICON HAIR
  {cod:'1208005', nome:'SILICON HAIR 1L',                                    linha:'Silicon Hair',       emb:'CX 6', qt:6,  unit:90.9},
  {cod:'1208500', nome:'SILICON HAIR PLATINUN MATIZ 1L',                     linha:'Silicon Hair',       emb:'CX 6', qt:6,  unit:90.9},
  {cod:'1208980', nome:'ESCOVA SILICON HAIR 165 ML',                         linha:'Silicon Hair',       emb:'CX 12',qt:12, unit:18.5},
  {cod:'1208758', nome:'ESCOVA SILICON HAIR 500 G',                          linha:'Silicon Hair',       emb:'CX 12',qt:12, unit:48},
  // ── D-TOX
  {cod:'1209404', nome:'D-TOX DE QUIABO 150G',                               linha:'D-Tox',              emb:'CX 18',qt:18, unit:15},
  {cod:'1209405', nome:'D-TOX DE TUTANO 150G',                               linha:'D-Tox',              emb:'CX 18',qt:18, unit:15},
  // ── BLEND PERFECT
  {cod:'5001',    nome:'DEEP SHAMPOO 1000 ML',                               linha:'Blend Perfect',      emb:'CX 6', qt:6,  unit:26},
  {cod:'5002',    nome:'ALISAMENTO 2B NANO - KERATINA 1000 ML',              linha:'Blend Perfect',      emb:'CX 6', qt:6,  unit:45.9},
  {cod:'5003',    nome:'COMPLEXO PROTEICO 500 ML',                           linha:'Blend Perfect',      emb:'CX 12',qt:12, unit:30.9},
  // ── MEUS CACHOS PROFISSIONAL
  {cod:'2000',    nome:'ATIVADOR DE CACHOS 1000ML',                          linha:'Meus Cachos Prof.',  emb:'CX 6', qt:6,  unit:35.9},
  {cod:'1204461', nome:'SHAMPOO HIDRATANTE 1000ML',                          linha:'Meus Cachos Prof.',  emb:'CX 6', qt:6,  unit:35.9},
  {cod:'2002',    nome:'BLEND DE OLEO MEUS CACHOS 60 ML',                    linha:'Meus Cachos Prof.',  emb:'CX 12',qt:12, unit:17},
  {cod:'2007',    nome:'CRISTALIZADOR UMIDIFICADOR 200 ML',                  linha:'Meus Cachos Prof.',  emb:'CX 12',qt:12, unit:15.9},
  {cod:'1204225', nome:'MASKS CURLS 1000ML',                                 linha:'Meus Cachos Prof.',  emb:'CX 6', qt:6,  unit:45.9},
  // ── MANUTENÇÃO MEUS CACHOS
  {cod:'1204224', nome:'WAVE CONTROL ATIVADOR DE CACHOS 500ML',              linha:'Meus Cachos Manut.', emb:'CX 12',qt:12, unit:25.9},
  {cod:'1204223', nome:'SHAMPOO HIDRATANTE MEUS CACHOS 500ML',               linha:'Meus Cachos Manut.', emb:'CX 12',qt:12, unit:19},
  {cod:'1204220', nome:'CO-WASH LIMPEZA DE CACHOS 500ML',                    linha:'Meus Cachos Manut.', emb:'CX 12',qt:12, unit:27},
  {cod:'1204226', nome:'MASKS CURLS 500ML',                                  linha:'Meus Cachos Manut.', emb:'CX 12',qt:12, unit:29},
  {cod:'1208759', nome:'GELATINA MEUS CACHOS 300G',                          linha:'Meus Cachos Manut.', emb:'CX 12',qt:12, unit:13},
  // ── DETOX CACHOS
  {cod:'1207357', nome:'SHAMPOO CACHOS DETOX 500ML',                         linha:'Detox Cachos',       emb:'CX 15',qt:15, unit:20},
  {cod:'1207358', nome:'MASCARA CACHOS DETOX 500ML',                         linha:'Detox Cachos',       emb:'CX 12',qt:12, unit:20},
  {cod:'1207359', nome:'ATIVADOR DE CACHOS DETOX 500ML',                     linha:'Detox Cachos',       emb:'CX 15',qt:15, unit:16.9},
  {cod:'1207360', nome:'ATIVADOR DE CACHOS DETOX 1000ML',                    linha:'Detox Cachos',       emb:'CX 6', qt:6,  unit:28},
  // ── CACHOS 3X1
  {cod:'1208907', nome:'SHAMPOO CACHOS ABACATE E COCO 1LT',                  linha:'Cachos 3x1',         emb:'CX 6', qt:6,  unit:25.9},
  {cod:'1208906', nome:'CREME DE PENTEAR 3X1 ABACATE E COCO 1KG',           linha:'Cachos 3x1',         emb:'CX 6', qt:6,  unit:25.9},
  {cod:'1208909', nome:'SHAMPOO CACHOS QUIABO VITAMINAS 1LT',                linha:'Cachos 3x1',         emb:'CX 6', qt:6,  unit:25.9},
  {cod:'1208908', nome:'CREME DE PENTEAR 3X1 QUIABO VITAMINAS 1KG',         linha:'Cachos 3x1',         emb:'CX 6', qt:6,  unit:25.9},
  {cod:'1208905', nome:'SHAMPOO CACHOS TUTANO 1LT',                          linha:'Cachos 3x1',         emb:'CX 6', qt:6,  unit:25.9},
  {cod:'1208904', nome:'CREME DE PENTEAR 3X1 TUTANO 1KG',                   linha:'Cachos 3x1',         emb:'CX 6', qt:6,  unit:25.9},
  // ── NATURAIS 300ML
  {cod:'1212433', nome:'SHAMPOO MANDIOCA 300ML',                             linha:'Naturais 300ml',     emb:'CX 6', qt:6,  unit:13},
  {cod:'1212434', nome:'CONDICIONADOR MANDIOCA 300ML',                       linha:'Naturais 300ml',     emb:'CX 6', qt:6,  unit:13},
  {cod:'1212435', nome:'MÁSCARA MANDIOCA 300ML',                             linha:'Naturais 300ml',     emb:'CX 6', qt:6,  unit:13},
  {cod:'1212430', nome:'SHAMPOO BANANA E MEL 300ML',                         linha:'Naturais 300ml',     emb:'CX 6', qt:6,  unit:13},
  {cod:'1212431', nome:'CONDICIONADOR BANANA E MEL 300ML',                   linha:'Naturais 300ml',     emb:'CX 6', qt:6,  unit:13},
  {cod:'1212432', nome:'MÁSCARA BANANA E MEL 300ML',                         linha:'Naturais 300ml',     emb:'CX 12',qt:12, unit:13},
  {cod:'1212427', nome:'SHAMPOO BROTO DE BAMBU 300ML',                       linha:'Naturais 300ml',     emb:'CX 12',qt:12, unit:13},
  {cod:'1212428', nome:'CONDICIONADOR BROTO DE BAMBU 300ML',                 linha:'Naturais 300ml',     emb:'CX 12',qt:12, unit:13},
  {cod:'1212429', nome:'MÁSCARA BROTO DE BAMBU 300ML',                       linha:'Naturais 300ml',     emb:'CX 12',qt:12, unit:13},
  // ── BIOTINA PRO
  {cod:'1207276', nome:'SHAMPOO BIOTINA PRO 500ML',                          linha:'Biotina Pro',        emb:'CX 11',qt:11, unit:16},
  {cod:'1207275', nome:'MASCARA BIOTINA PRO 500ML',                          linha:'Biotina Pro',        emb:'CX 11',qt:11, unit:16},
  {cod:'1207277', nome:'TÔNICO BIOTINA PRO 60ML',                            linha:'Biotina Pro',        emb:'CX 30',qt:30, unit:10.9},
  // ── JABORANDI E BIOTINA
  {cod:'1208900', nome:'SHAMPOO JABORANDI E BIOTINA 250ML',                  linha:'Jaborandi Biotina',  emb:'CX 12',qt:12, unit:14},
  {cod:'1208901', nome:'CONDICIONADOR JABORANDI E BIOTINA 250ML',            linha:'Jaborandi Biotina',  emb:'CX 12',qt:12, unit:14},
  {cod:'1208902', nome:'TÔNICO JABORANDI E BIOTINA 125ML',                   linha:'Jaborandi Biotina',  emb:'CX 12',qt:12, unit:15.9},
  {cod:'1208903', nome:'MASCARA JABORANDI E BIOTINA 250GR',                  linha:'Jaborandi Biotina',  emb:'CX 12',qt:12, unit:14},
  // ── BLOND CARE
  {cod:'11007',   nome:'SHAMPOO BLOND 300ML',                                linha:'Blond Care',         emb:'CX 6', qt:6,  unit:15},
  {cod:'11008',   nome:'RESTORE BLOND 300GR',                                linha:'Blond Care',         emb:'CX 6', qt:6,  unit:16},
  {cod:'1206229', nome:'MASCARA BLOND 300GR',                                linha:'Blond Care',         emb:'CX 12',qt:12, unit:20},
  {cod:'120659',  nome:'MASCARA BLOND 500GR',                                linha:'Blond Care',         emb:'CX 12',qt:12, unit:28},
  // ── PLATINUN EDITION
  {cod:'1205925', nome:'SHAMPOO PLATINUN EDITION 300ML',                     linha:'Platinun Edition',   emb:'CX 12',qt:12, unit:17},
  {cod:'1205926', nome:'CONDICIONADOR PLATINUN EDITION 300ML',               linha:'Platinun Edition',   emb:'CX 12',qt:12, unit:19},
  {cod:'1205966', nome:'MASCARA COLOR PLATINUN EDITION 300G',                linha:'Platinun Edition',   emb:'CX 12',qt:12, unit:20},
  {cod:'120769',  nome:'LUMINA COLOR BLACK EDITION 500G',                    linha:'Platinun Edition',   emb:'CX 12',qt:12, unit:45.9},
  // ── DETRA COLORS
  {cod:'120313',  nome:'CREME OXIDANTE 1,9% 6VL 900ML',                      linha:'Detra Colors',       emb:'CX 6', qt:6,  unit:18.9},
  {cod:'1205874', nome:'CREME OXIDANTE 13 VOL 900ML',                        linha:'Detra Colors',       emb:'CX 6', qt:6,  unit:18.9},
  {cod:'1205007', nome:'CREME OXIDANTE 10 VOL 900ML',                        linha:'Detra Colors',       emb:'CX 6', qt:6,  unit:18.9},
  {cod:'11003',   nome:'CREME OXIDANTE 20 VL 900ML',                         linha:'Detra Colors',       emb:'CX 6', qt:6,  unit:18.9},
  {cod:'11004',   nome:'CREME OXIDANTE 30 VL 900ML',                         linha:'Detra Colors',       emb:'CX 6', qt:6,  unit:18.9},
  {cod:'11011',   nome:'CREME OXIDANTE 40 VL 900ML',                         linha:'Detra Colors',       emb:'CX 6', qt:6,  unit:18.9},
  {cod:'1205465', nome:'CREME OXIDANTE 10 VOL 90G',                          linha:'Detra Colors',       emb:'CX 24',qt:24, unit:2.5},
  {cod:'1205467', nome:'CREME OXIDANTE 20 VOL 90G',                          linha:'Detra Colors',       emb:'CX 24',qt:24, unit:2.5},
  {cod:'1205468', nome:'CREME OXIDANTE 30 VOL 90G',                          linha:'Detra Colors',       emb:'CX 24',qt:24, unit:2.5},
  {cod:'1205471', nome:'CREME OXIDANTE 40 VOL 90G',                          linha:'Detra Colors',       emb:'CX 24',qt:24, unit:2.5},
  {cod:'1205928', nome:'PÓ DESCOLORANTE T-PLEX 500GR',                       linha:'Detra Colors',       emb:'CX 12',qt:12, unit:45},
  {cod:'1205796', nome:'PÓ DESCOLORANTE 11 ÓLEOS 500GR',                     linha:'Detra Colors',       emb:'CX 12',qt:12, unit:45},
  {cod:'1208925', nome:'PÓ DESCOLORANTE T-PLEX 250GR',                       linha:'Detra Colors',       emb:'CX 12',qt:12, unit:28},
  {cod:'1208926', nome:'PÓ DESCOLORANTE 11 ÓLEOS 250GR',                     linha:'Detra Colors',       emb:'CX 12',qt:12, unit:28},
  // ── METAL DETOX
  {cod:'1211225', nome:'SHAMPOO ACID. METAL DETOX 300ML',                    linha:'Metal Detox',        emb:'CX 12',qt:12, unit:20.9},
  {cod:'1212229', nome:'SPRAY ACID. METAL DETOX 300ML',                      linha:'Metal Detox',        emb:'CX 12',qt:12, unit:20.9},
  {cod:'1211227', nome:'MASCARA ACID. METAL DETOX 300ML',                    linha:'Metal Detox',        emb:'CX 12',qt:12, unit:25.9},
  {cod:'1211226', nome:'SHAMPOO ACID. METAL DETOX 500ML',                    linha:'Metal Detox',        emb:'CX 12',qt:12, unit:30.9},
  {cod:'1211230', nome:'SPRAY ACID. METAL DETOX 500ML',                      linha:'Metal Detox',        emb:'CX 12',qt:12, unit:30.9},
  {cod:'1211228', nome:'MASCARA ACID. METAL DETOX 500ML',                    linha:'Metal Detox',        emb:'CX 12',qt:12, unit:35.9},
  // ── CABELO E CORPO
  {cod:'1210978', nome:'HIDRATANTE CORPORAL 212 VIP ROSE 150G',              linha:'Cabelo e Corpo',     emb:'CX 12',qt:12, unit:12},
  {cod

