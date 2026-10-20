```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Ebim Barbeiro - Agendamento Online</title>
    <!-- Meta tags PWA / Mobile -->
    <meta name="theme-color" content="#0f0f11">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-title" content="Ebim Barbeiro">
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        gold: {
                            300: '#fde047',
                            400: '#facc15',
                            500: '#eab308',
                            600: '#ca8a04',
                            700: '#a16207',
                        },
                        dark: {
                            950: '#09090b',
                            900: '#0f0f11',
                            800: '#18181b',
                            700: '#27272a',
                            600: '#3f3f46',
                        }
                    },
                    fontFamily: {
                        heading: ['Cinzel', 'serif'],
                        body: ['Inter', 'sans-serif'],
                    }
                }
            }
        }
    </script>
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #09090b;
            color: #f4f4f5;
        }
        .font-heading {
            font-family: 'Cinzel', serif;
        }
        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #18181b;
        }
        ::-webkit-scrollbar-thumb {
            background: #3f3f46;
            border-radius: 3px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #eab308;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col justify-between antialiased selection:bg-gold-500 selection:text-black">

    <!-- Header Navigation -->
    <header class="bg-dark-900/90 backdrop-blur-md border-b border-dark-700/80 sticky top-0 z-50 shadow-xl">
        <div class="max-w-md mx-auto px-4 py-3.5 flex justify-between items-center">
            <div class="flex items-center space-x-2.5">
                <div class="w-9 h-9 rounded-full bg-gradient-to-tr from-gold-700 to-gold-400 flex items-center justify-center shadow-lg shadow-gold-500/20">
                    <i class="fa-solid fa-scissors text-black font-bold text-base transform -rotate-45"></i>
                </div>
                <div>
                    <span class="font-heading font-extrabold text-lg tracking-wider text-white block leading-tight">EBIM <span class="text-gold-400">BARBEIRO</span></span>
                    <span class="text-[9px] uppercase tracking-widest text-zinc-400 font-medium">Estilo & Precisão</span>
                </div>
            </div>
            <button onclick="toggleView('barber')" id="toggle-view-btn" class="text-xs bg-dark-800 hover:bg-gold-500 hover:text-black text-gold-400 font-semibold py-1.5 px-3 rounded-lg border border-gold-500/30 transition duration-200 flex items-center gap-1.5 shadow-sm">
                <i class="fa-solid fa-user-lock"></i>
                <span>Painel Ebim</span>
            </button>
        </div>
    </header>

    <main class="max-w-md mx-auto w-full px-4 py-6 flex-grow">

        <!-- ALERTA / TOAST NOTIFICATION -->
        <div id="toast" class="hidden fixed top-16 left-1/2 transform -translate-x-1/2 z-50 bg-gold-500 text-black px-4 py-2.5 rounded-xl shadow-2xl font-semibold text-xs flex items-center gap-2 border border-gold-300">
            <i id="toast-icon" class="fa-solid fa-circle-info text-sm"></i>
            <span id="toast-msg">Mensagem</span>
        </div>

        <!-- ================= VISÃO DO CLIENTE (AGENDAMENTO) ================= -->
        <section id="client-view" class="space-y-6">
            
            <!-- Banner Inicial -->
            <div class="text-center py-2 border-b border-dark-800">
                <h1 class="font-heading text-2xl font-bold text-white tracking-wide">Agende Seu Horário</h1>
                <p class="text-xs text-zinc-400 mt-1">Atendimento individual com até 1 hora de duração.</p>
            </div>

            <form id="booking-form" onsubmit="handleBooking(event)" class="space-y-5">
                
                <!-- 1. Dados Pessoais -->
                <div class="bg-dark-900 p-4 rounded-2xl border border-dark-800 shadow-xl space-y-3">
                    <h2 class="text-xs font-bold text-gold-400 uppercase tracking-wider flex items-center gap-2">
                        <i class="fa-solid fa-user text-gold-500"></i> 1. Seus Dados
                    </h2>
                    <div>
                        <label class="block text-xs text-zinc-300 mb-1 font-medium">Seu Nome *</label>
                        <input type="text" id="client-name" required placeholder="Digite seu nome completo" 
                            class="w-full bg-dark-950 border border-dark-700 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-gold-500 transition placeholder-zinc-600">
                    </div>
                    <div>
                        <label class="block text-xs text-zinc-300 mb-1 font-medium">Seu WhatsApp / Telefone *</label>
                        <input type="tel" id="client-phone" required placeholder="(35) 99999-9999" 
                            class="w-full bg-dark-950 border border-dark-700 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-gold-500 transition placeholder-zinc-600">
                    </div>
                </div>

                <!-- 2. Escolha do Serviço -->
                <div class="bg-dark-900 p-4 rounded-2xl border border-dark-800 shadow-xl space-y-3">
                    <h2 class="text-xs font-bold text-gold-400 uppercase tracking-wider flex items-center gap-2">
                        <i class="fa-solid fa-cut text-gold-500"></i> 2. Escolha o Serviço
                    </h2>
                    <div class="grid grid-cols-1 gap-2.5">
                        
                        <!-- Opção Cabelo -->
                        <label class="relative flex items-center justify-between p-3.5 rounded-xl border border-dark-700 bg-dark-950 cursor-pointer hover:border-gold-500/60 transition group">
                            <div class="flex items-center gap-3">
                                <input type="radio" name="service" value="Cabelo" data-price="35" class="accent-gold-500 text-gold-500 w-4 h-4" required checked onchange="updateTotal()">
                                <div>
                                    <p class="font-medium text-sm text-white group-hover:text-gold-400 transition">Apenas Cabelo</p>
                                    <p class="text-[11px] text-zinc-400">Corte completo no estilo</p>
                                </div>
                            </div>
                            <span class="font-bold text-gold-400 text-sm bg-dark-800 px-2.5 py-1 rounded-lg border border-dark-700">R$ 35,00</span>
                        </label>

                        <!-- Opção Barba -->
                        <label class="relative flex items-center justify-between p-3.5 rounded-xl border border-dark-700 bg-dark-950 cursor-pointer hover:border-gold-500/60 transition group">
                            <div class="flex items-center gap-3">
                                <input type="radio" name="service" value="Barba" data-price="30" class="accent-gold-500 text-gold-500 w-4 h-4" onchange="updateTotal()">
                                <div>
                                    <p class="font-medium text-sm text-white group-hover:text-gold-400 transition">Apenas Barba</p>
                                    <p class="text-[11px] text-zinc-400">Modelagem, navalha e alinhamento</p>
                                </div>
                            </div>
                            <span class="font-bold text-gold-400 text-sm bg-dark-800 px-2.5 py-1 rounded-lg border border-dark-700">R$ 30,00</span>
                        </label>

                        <!-- Opção Combo -->
                        <label class="relative flex items-center justify-between p-3.5 rounded-xl border-2 border-gold-500/50 bg-gradient-to-r from-gold-500/10 to-transparent cursor-pointer hover:border-gold-500 transition group">
                            <div class="flex items-center gap-3">
                                <input type="radio" name="service" value="Combo Cabelo + Barba" data-price="50" class="accent-gold-500 text-gold-500 w-4 h-4" onchange="updateTotal()">
                                <div>
                                    <div class="flex items-center gap-1.5">
                                        <p class="font-bold text-sm text-white group-hover:text-gold-400 transition">Cabelo + Barba</p>
                                        <span class="bg-gold-500 text-black font-extrabold text-[9px] px-1.5 py-0.5 rounded uppercase">Desconto</span>
                                    </div>
                                    <p class="text-[11px] text-zinc-400">Combo completo (Economize R$ 15)</p>
                                </div>
                            </div>
                            <span class="font-extrabold text-gold-400 text-sm bg-dark-800 px-2.5 py-1 rounded-lg border border-gold-500/30">R$ 50,00</span>
                        </label>

                    </div>
                </div>

                <!-- 3. Data e Horário -->
                <div class="bg-dark-900 p-4 rounded-2xl border border-dark-800 shadow-xl space-y-3">
                    <h2 class="text-xs font-bold text-gold-400 uppercase tracking-wider flex items-center gap-2">
                        <i class="fa-solid fa-calendar-days text-gold-500"></i> 3. Data e Horário
                    </h2>
                    
                    <div>
                        <label class="block text-xs text-zinc-300 mb-1 font-medium">Escolha o Dia (Segunda a Sexta) *</label>
                        <input type="date" id="booking-date" required onchange="handleDateChange()" 
                            class="w-full bg-dark-950 border border-dark-700 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-gold-500 transition">
                        <p id="date-warning" class="text-xs text-red-400 mt-1.5 hidden flex items-center gap-1">
                            <i class="fa-solid fa-circle-exclamation"></i>
                            <span>Atendimentos apenas de Segunda a Sexta-feira.</span>
                        </p>
                    </div>

                    <div>
                        <label class="block text-xs text-zinc-300 mb-2 font-medium">Horários Disponíveis *</label>
                        <div id="slots-container" class="grid grid-cols-3 gap-2">
                            <p class="text-xs text-zinc-500 col-span-3 text-center py-4 bg-dark-950 rounded-xl border border-dark-800">Selecione uma data para ver os horários.</p>
                        </div>
                        <input type="hidden" id="selected-slot" required>
                    </div>
                </div>

                <!-- Resumo e Envio -->
                <div class="bg-dark-900 p-4 rounded-2xl border border-dark-800 shadow-xl space-y-3">
                    <div class="flex justify-between items-center text-xs border-b border-dark-800 pb-2.5">
                        <span class="text-zinc-400">Tempo de Atendimento:</span>
                        <span class="text-white font-semibold flex items-center gap-1">
                            <i class="fa-regular fa-clock text-gold-500"></i> Até 1 hora
                        </span>
                    </div>
                    <div class="flex justify-between items-center text-sm font-bold">
                        <span class="text-white">Valor Total:</span>
                        <span id="total-price" class="text-gold-400 text-xl font-heading">R$ 35,00</span>
                    </div>

                    <button type="submit" class="w-full bg-emerald-600 hover:bg-emerald-500 active:bg-emerald-700 text-white font-bold py-3.5 px-4 rounded-xl shadow-lg shadow-emerald-950/40 transition duration-200 flex items-center justify-center gap-2 text-sm">
                        <i class="fa-brands fa-whatsapp text-lg"></i>
                        <span>Confirmar no WhatsApp do Ebim</span>
                    </button>
                    <p class="text-[10px] text-center text-zinc-500">Você será redirecionado para o WhatsApp com os detalhes da reserva.</p>
                </div>

            </form>
        </section>

        <!-- ================= VISÃO DO BARBEIRO (PAINEL DE CONTROLE) ================= -->
        <section id="barber-view" class="space-y-6 hidden">
            
            <div class="flex justify-between items-center border-b border-dark-800 pb-3">
                <div>
                    <h1 class="font-heading text-xl font-bold text-white">Painel do Ebim Barbeiro</h1>
                    <p class="text-xs text-zinc-400">Gestão dos agendamentos recebidos</p>
                </div>
                <button onclick="toggleView('client')" class="text-xs text-gold-400 hover:underline flex items-center gap-1">
                    <i class="fa-solid fa-arrow-left"></i> Voltar ao site
                </button>
            </div>

            <!-- Configuração do Telefone -->
            <div class="bg-dark-900 p-4 rounded-2xl border border-dark-800 shadow-xl space-y-3">
                <h2 class="text-xs font-bold text-gold-400 uppercase tracking-wider flex items-center gap-2">
                    <i class="fa-solid fa-phone-flip text-gold-500"></i> Seu Telefone de Recebimento
                </h2>
                <div>
                    <label class="block text-xs text-zinc-300 mb-1">WhatsApp Comercial (com DDD)</label>
                    <div class="flex gap-2">
                        <input type="tel" id="barber-phone-config" placeholder="5535974001097" 
                            class="flex-1 bg-dark-950 border border-dark-700 rounded-xl px-3 py-2 text-xs text-white focus:outline-none focus:border-gold-500">
                        <button onclick="saveBarberPhone()" class="bg-gold-500 hover:bg-gold-600 text-black font-bold px-3.5 py-2 rounded-xl text-xs transition">
                            Salvar
                        </button>
                    </div>
                    <p class="text-[10px] text-zinc-500 mt-1.5">Padrão pré-configurado: 5535974001097</p>
                </div>
            </div>

            <!-- Lista de Agendamentos -->
            <div class="bg-dark-900 p-4 rounded-2xl border border-dark-800 shadow-xl space-y-3">
                <div class="flex justify-between items-center">
                    <h2 class="text-xs font-bold text-gold-400 uppercase tracking-wider flex items-center gap-2">
                        <i class="fa-solid fa-list-check text-gold-500"></i> Horários Ocupados
                    </h2>
                    <button onclick="clearAllAppointments()" class="text-[11px] text-red-400 hover:text-red-300 hover:underline">
                        Limpar Todos
                    </button>
                </div>

                <div id="appointments-list" class="space-y-2 mt-2">
                    <!-- Agendamentos injetados via JS -->
                </div>
            </div>

        </section>

    </main>

    <!-- Footer -->
    <footer class="bg-dark-900/50 border-t border-dark-800/80 py-4 text-center text-xs text-zinc-500">
        <p class="font-heading tracking-widest text-zinc-400 font-semibold mb-0.5">EBIM BARBEIRO</p>
        <p class="text-[10px]">© <span id="year"></span> Todos os direitos reservados.</p>
    </footer>

    <!-- SCRIPT DA APLICAÇÃO -->
    <script>
        // Configurações e Estado
        const AVAILABLE_TIMES = ["09:00", "10:00", "11:00", "14:00", "15:00", "16:00"];
        let defaultBarberPhone = "5535974001097"; // WhatsApp Ebim Barbeiro pré-configurado
        
        // Elementos DOM
        const clientView = document.getElementById('client-view');
        const barberView = document.getElementById('barber-view');
        const toggleBtn = document.getElementById('toggle-view-btn');
        const dateInput = document.getElementById('booking-date');
        const slotsContainer = document.getElementById('slots-container');
        const selectedSlotInput = document.getElementById('selected-slot');
        const dateWarning = document.getElementById('date-warning');
        const barberPhoneConfig = document.getElementById('barber-phone-config');

        // Inicialização
        document.getElementById('year').textContent = new Date().getFullYear();
        
        // Configurar data mínima (hoje)
        const todayStr = new Date().toISOString().split('T')[0];
        dateInput.min = todayStr;

        // Carregar número do WhatsApp (usa o padrão do Ebim se não alterado)
        const savedPhone = localStorage.getItem('ebim_barber_whatsapp');
        if (savedPhone) {
            defaultBarberPhone = savedPhone;
        }
        barberPhoneConfig.value = defaultBarberPhone;

        // Função de Alertas (Toast)
        function showToast(msg, isError = false) {
            const toast = document.getElementById('toast');
            const toastMsg = document.getElementById('toast-msg');
            const toastIcon = document.getElementById('toast-icon');

            toastMsg.textContent = msg;
            if(isError) {
                toast.classList.remove('bg-gold-500', 'text-black');
                toast.classList.add('bg-red-600', 'text-white');
                toastIcon.className = "fa-solid fa-circle-exclamation text-sm";
            } else {
                toast.classList.remove('bg-red-600', 'text-white');
                toast.classList.add('bg-gold-500', 'text-black');
                toastIcon.className = "fa-solid fa-circle-check text-sm";
            }

            toast.classList.remove('hidden');
            setTimeout(() => {
                toast.classList.add('hidden');
            }, 3000);
        }

        // Alternar entre Telas (Cliente / Painel)
        function toggleView(view) {
            if(view === 'barber') {
                clientView.classList.add('hidden');
                barberView.classList.remove('hidden');
                toggleBtn.innerHTML = `<i class="fa-solid fa-calendar"></i><span>Ver Agendamento</span>`;
                loadBarberAppointments();
            } else {
                barberView.classList.add('hidden');
                clientView.classList.remove('hidden');
                toggleBtn.innerHTML = `<i class="fa-solid fa-user-lock"></i><span>Painel Ebim</span>`;
            }
        }

        // Atualizar Valor Total na Tela
        function updateTotal() {
            const selectedService = document.querySelector('input[name="service"]:checked');
            if(selectedService) {
                const price = selectedService.getAttribute('data-price');
                document.getElementById('total-price').textContent = `R$ ${parseFloat(price).toFixed(2).replace('.', ',')}`;
            }
        }

        // Validar Dias Úteis e Carregar Horários
        function handleDateChange() {
            const selectedDateVal = dateInput.value;
            if(!selectedDateVal) return;

            // Converter para objeto Date sem fuso horário interferindo
            const parts = selectedDateVal.split('-');
            const selectedDate = new Date(parts[0], parts[1] - 1, parts[2]);
            const dayOfWeek = selectedDate.getDay(); // 0 = Domingo, 6 = Sábado

            // Travar Fim de Semana (Apenas Segunda a Sexta)
            if(dayOfWeek === 0 || dayOfWeek === 6) {
                dateWarning.classList.remove('hidden');
                slotsContainer.innerHTML = `<p class="text-xs text-red-400 col-span-3 text-center py-4 bg-red-950/30 border border-red-900/50 rounded-xl">Ebim Barbeiro atende apenas de segunda a sexta-feira.</p>`;
                selectedSlotInput.value = '';
                return;
            } else {
                dateWarning.classList.add('hidden');
            }

            renderTimeSlots(selectedDateVal);
        }

        // Renderizar Grade de Horários Disponíveis
        function renderTimeSlots(dateStr) {
            slotsContainer.innerHTML = '';
            selectedSlotInput.value = '';

            // Buscar agendamentos do localStorage
            const appointments = JSON.parse(localStorage.getItem('ebim_appointments') || '[]');
            
            // Horários já reservados na data escolhida
            const occupiedTimes = appointments
                .filter(app => app.date === dateStr)
                .map(app => app.time);

            AVAILABLE_TIMES.forEach(time => {
                const isOccupied = occupiedTimes.includes(time);
                
                const btn = document.createElement('button');
                btn.type = 'button';
                btn.className = `py-2.5 px-3 text-xs font-semibold rounded-xl border transition duration-150 flex flex-col items-center justify-center gap-0.5 ${
                    isOccupied 
                    ? 'bg-dark-950 border-dark-800 text-zinc-600 cursor-not-allowed line-through' 
                    : 'bg-dark-950 border-dark-700 text-zinc-200 hover:border-gold-500 hover:text-gold-400'
                }`;

                btn.innerHTML = `
                    <span class="text-sm font-bold">${time}</span>
                    <span class="text-[9px] font-normal ${isOccupied ? 'text-red-500 font-semibold' : 'text-zinc-500'}">${isOccupied ? 'Indisponível' : 'Livre'}</span>
                `;

                if(!isOccupied) {
                    btn.onclick = () => selectSlot(btn, time);
                } else {
                    btn.disabled = true;
                }

                slotsContainer.appendChild(btn);
            });
        }

        // Seleção do botão de horário
        function selectSlot(element, time) {
            const buttons = slotsContainer.querySelectorAll('button');
            buttons.forEach(b => {
                if(!b.disabled) {
                    b.className = 'py-2.5 px-3 text-xs font-semibold rounded-xl border border-dark-700 bg-dark-950 text-zinc-200 hover:border-gold-500 hover:text-gold-400 flex flex-col items-center justify-center gap-0.5';
                }
            });

            element.className = 'py-2.5 px-3 text-xs font-semibold rounded-xl border-2 border-gold-500 bg-gold-500/10 text-gold-400 flex flex-col items-center justify-center gap-0.5 shadow-md shadow-gold-500/10';
            selectedSlotInput.value = time;
        }

        // Submissão do Formulário de Agendamento
        function handleBooking(e) {
            e.preventDefault();

            const name = document.getElementById('client-name').value.trim();
            const phone = document.getElementById('client-phone').value.trim();
            const date = dateInput.value;
            const time = selectedSlotInput.value;
            const serviceRadio = document.querySelector('input[name="service"]:checked');

            if(!date) {
                showToast('Selecione uma data!', true);
                return;
            }

            if(!time) {
                showToast('Por favor, selecione um horário!', true);
                return;
            }

            const serviceName = serviceRadio.value;
            const servicePrice = serviceRadio.getAttribute('data-price');

            // Formatando Data (DD/MM/AAAA)
            const dateParts = date.split('-');
            const formattedDate = `${dateParts[2]}/${dateParts[1]}/${dateParts[0]}`;

            // Salvar no LocalStorage para bloquear o horário
            const newAppointment = {
                id: Date.now(),
                name,
                phone,
                date,
                formattedDate,
                time,
                serviceName,
                price: servicePrice
            };

            const appointments = JSON.parse(localStorage.getItem('ebim_appointments') || '[]');
            appointments.push(newAppointment);
            localStorage.setItem('ebim_appointments', JSON.stringify(appointments));

            // Mensagem formatada do WhatsApp
            const message = `👋 *Novo Agendamento - Ebim Barbeiro*\n\n` +
                            `👤 *Cliente:* ${name}\n` +
                            `📱 *Contato:* ${phone}\n` +
                            `✂️ *Serviço:* ${serviceName}\n` +
                            `📅 *Data:* ${formattedDate}\n` +
                            `⏰ *Horário:* ${time}h\n` +
                            `💰 *Valor:* R$ ${parseFloat(servicePrice).toFixed(2).replace('.', ',')}\n\n` +
                            `Gostaria de confirmar o meu agendamento!`;

            const encodedMessage = encodeURIComponent(message);
            const whatsappUrl = `https://wa.me/${defaultBarberPhone}?text=${encodedMessage}`;

            showToast('Agendando... Redirecionando para WhatsApp');

            setTimeout(() => {
                window.open(whatsappUrl, '_blank');
                renderTimeSlots(date);
            }, 800);
        }

        // Salvar Telefone no Painel
        function saveBarberPhone() {
            const phoneVal = barberPhoneConfig.value.replace(/\D/g, '');
            if(!phoneVal || phoneVal.length < 10) {
                showToast('Insira um número válido com DDD!', true);
                return;
            }
            defaultBarberPhone = phoneVal;
            localStorage.setItem('ebim_barber_whatsapp', phoneVal);
            showToast('WhatsApp do Ebim atualizado!');
        }

        // Listar Horários no Painel
        function loadBarberAppointments() {
            const container = document.getElementById('appointments-list');
            const appointments = JSON.parse(localStorage.getItem('ebim_appointments') || '[]');

            if(appointments.length === 0) {
                container.innerHTML = `<p class="text-xs text-zinc-500 text-center py-6 bg-dark-950 rounded-xl border border-dark-800">Nenhum agendamento gravado.</p>`;
                return;
            }

            appointments.sort((a, b) => new Date(`${a.date}T${a.time}`) - new Date(`${b.date}T${b.time}`));

            container.innerHTML = '';
            appointments.forEach(app => {
                const card = document.createElement('div');
                card.className = 'bg-dark-950 border border-dark-800 p-3 rounded-xl flex justify-between items-center';
                card.innerHTML = `
                    <div>
                        <p class="text-xs font-bold text-white">${app.name} <span class="text-zinc-500 font-normal">(${app.phone})</span></p>
                        <p class="text-xs text-gold-400 font-semibold">${app.serviceName} - R$ ${parseFloat(app.price).toFixed(2).replace('.', ',')}</p>
                        <p class="text-[10px] text-zinc-400"><i class="fa-regular fa-calendar text-[9px] text-gold-500"></i> ${app.formattedDate} às <strong class="text-white">${app.time}h</strong></p>
                    </div>
                    <button onclick="deleteAppointment(${app.id})" class="text-red-400 hover:text-red-300 p-2 text-xs" title="Cancelar Agendamento">
                        <i class="fa-solid fa-trash-can"></i>
                    </button>
                `;
                container.appendChild(card);
            });
        }

        // Desmarcar Agendamento
        function deleteAppointment(id) {
            if(confirm('Cancelar e liberar este horário?')) {
                let appointments = JSON.parse(localStorage.getItem('ebim_appointments') || '[]');
                appointments = appointments.filter(app => app.id !== id);
                localStorage.setItem('ebim_appointments', JSON.stringify(appointments));
                loadBarberAppointments();
                showToast('Horário liberado!');
            }
        }

        // Limpar Todos
        function clearAllAppointments() {
            if(confirm('Deseja apagar TODOS os agendamentos registrados?')) {
                localStorage.removeItem('ebim_appointments');
                loadBarberAppointments();
                showToast('Todos os registros foram removidos.');
            }
        }
    </script>
</body>
</html>
```