
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Filoporã - O Amigo do Saber Bom e Verdadeiro</title>
    <!-- Carrega Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Configuração do Tailwind com a fonte Inter -->
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f7f7f7;
            color: #1e293b; /* slate-800 */
        }
        .section-image {
            background-size: cover;
            background-position: center;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col">

    <!-- Configuração Firebase/Firestore -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, addDoc, onSnapshot, collection, query, orderBy, setLogLevel } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // Variáveis globais fornecidas pelo ambiente Canvas
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
        const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : {};
        const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;

        let db = null;
        let auth = null;
        let currentUserId = null;

        // Função utilitária para conversão de ArrayBuffer para base64 (usada para TTS, mas mantida como boa prática)
        function base64ToArrayBuffer(base64) {
            const binaryString = atob(base64);
            const len = binaryString.length;
            const bytes = new Uint8Array(len);
            for (let i = 0; i < len; i++) {
                bytes[i] = binaryString.charCodeAt(i);
            }
            return bytes.buffer;
        }

        // Função de utilidade para implementar a lógica de backoff exponencial
        async function fetchWithExponentialBackoff(apiUrl, payload, maxRetries = 5) {
            for (let attempt = 0; attempt < maxRetries; attempt++) {
                try {
                    const response = await fetch(apiUrl, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });

                    if (!response.ok) {
                        if (response.status === 429 && attempt < maxRetries - 1) {
                            const delay = Math.pow(2, attempt) * 1000 + Math.random() * 1000;
                            await new Promise(resolve => setTimeout(resolve, delay));
                            continue; // Retry
                        }
                        throw new Error(`Erro HTTP: ${response.status}`);
                    }
                    return await response.json();
                } catch (error) {
                    console.error("Erro na tentativa de fetch:", error);
                    if (attempt === maxRetries - 1) throw error;
                    // Se o erro não for 429, ainda tentamos o backoff no caso de falhas de rede.
                    const delay = Math.pow(2, attempt) * 1000 + Math.random() * 1000;
                    await new Promise(resolve => setTimeout(resolve, delay));
                }
            }
        }

        // Função principal para inicialização e autenticação
        window.initializeFirebase = async () => {
            try {
                const app = initializeApp(firebaseConfig);
                db = getFirestore(app);
                auth = getAuth(app);
                setLogLevel('debug'); // Ativa logs de debug

                // Autenticação: tenta token customizado ou anônima
                if (initialAuthToken) {
                    await signInWithCustomToken(auth, initialAuthToken);
                } else {
                    await signInAnonymously(auth);
                }

                // Listener de autenticação para definir o ID do usuário e iniciar a UI
                onAuthStateChanged(auth, (user) => {
                    if (user) {
                        currentUserId = user.uid;
                        console.log("Usuário autenticado:", currentUserId);
                        // A interface de administrador (botão) foi removida, mas o userId ainda é necessário para salvar o autor do material.
                    } else {
                        currentUserId = crypto.randomUUID(); // ID temporário se anônimo
                        console.log("Usuário não autenticado, usando ID temporário:", currentUserId);
                    }
                    // Garante que o fetch de dados e a geração de imagem só ocorrem após o estado de auth ser resolvido
                    window.fetchMaterials();
                    // PROMPT ATUALIZADO: Foco em nitidez, brilho e cores vívidas para o mapa mundi
                    window.generateBannerImage("Fotografia ultra realista e vívida, 8K, alto contraste: Mapa mundi estilizado, nítido e com iluminação forte, mostrando todos os continentes conectados por linhas de neon vibrantes de cor verde-água (teal), rosa e laranja. As linhas formam uma rede de conhecimento bidirecional, destacando a sabedoria coletiva. Foco nítido em todos os elementos, cores saturadas e brilhantes.");
                    
                    // GERAÇÃO DE IMAGENS DAS SEÇÕES APÓS A AUTENTICAÇÃO
                    // PROMPT REVISADO: Trilhas
                    window.generateSectionImage('trilhasImage', "Imagem abstrata e alegre de uma jornada filosófica ou caminho com degraus iluminados, estilo conceitual moderno e cores como verde-água e amarelo vibrante.");
                    // PROMPT REVISADO: Recursos
                    window.generateSectionImage('recursosImage', "Imagem conceitual de diversas ferramentas de ensino filosóficas em torno de um livro central brilhante, refletindo colaboração e sabedoria. Use cores laranja e azul brilhante, estilo dinâmico.");
                });
            } catch (error) {
                console.error("Erro ao inicializar Firebase ou autenticar:", error);
                // Mesmo com erro, tenta carregar a página
                window.fetchMaterials();
            }
        };

        // Função para gerar a imagem do banner usando o modelo gemini-2.5-flash-image-preview
        window.generateBannerImage = async (prompt) => {
            const loadingEl = document.getElementById('imageLoading');
            const bannerEl = document.getElementById('mainBanner');
            loadingEl.classList.remove('hidden');
            bannerEl.style.backgroundImage = 'none';

            const apiKey = "";
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-image-preview:generateContent?key=${apiKey}`;

            const payload = {
                contents: [{
                    parts: [{ text: prompt }]
                }],
                generationConfig: {
                    responseModalities: ['TEXT', 'IMAGE']
                },
            };

            try {
                const result = await fetchWithExponentialBackoff(apiUrl, payload);
                const base64Data = result?.candidates?.[0]?.content?.parts?.find(p => p.inlineData)?.inlineData?.data;

                if (base64Data) {
                    const imageUrl = `data:image/png;base64,${base64Data}`;
                    // GRADIENTE VIBRANTE (Teal e Pink/Magenta)
                    bannerEl.style.backgroundImage = `linear-gradient(to right, rgba(20, 184, 166, 0.7), rgba(236, 72, 153, 0.7)), url('${imageUrl}')`;
                    bannerEl.classList.remove('bg-gray-700');
                } else {
                    console.error("Geração de imagem falhou ou retornou dados incompletos.");
                    // Fallback para cor se a imagem falhar (Teal e Pink)
                    bannerEl.style.backgroundImage = 'linear-gradient(to right, #14b8a6, #ec4899)';
                }
            } catch (error) {
                console.error("Erro durante a chamada da API de imagem:", error);
                // Fallback para cor em caso de erro na API (Teal e Pink)
                bannerEl.style.backgroundImage = 'linear-gradient(to right, #14b8a6, #ec4899)';
            } finally {
                loadingEl.classList.add('hidden');
            }
        };

        // Função para gerar a imagem de uma seção
        window.generateSectionImage = async (elementId, prompt) => {
            const loadingEl = document.getElementById(`${elementId}Loading`);
            const imageEl = document.getElementById(elementId);
            if (!imageEl || !loadingEl) return;

            loadingEl.classList.remove('hidden');
            imageEl.style.backgroundImage = 'none';
            imageEl.classList.add('bg-gray-300'); // Placeholder background

            const apiKey = "";
            // Usando o modelo de fallback para imagem
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-image-preview:generateContent?key=${apiKey}`;

            const payload = {
                contents: [{
                    parts: [{ text: prompt }]
                }],
                generationConfig: {
                    responseModalities: ['TEXT', 'IMAGE']
                },
            };

            try {
                const result = await fetchWithExponentialBackoff(apiUrl, payload);
                const base64Data = result?.candidates?.[0]?.content?.parts?.find(p => p.inlineData)?.inlineData?.data;

                if (base64Data) {
                    const imageUrl = `data:image/png;base64,${base64Data}`;
                    imageEl.style.backgroundImage = `url('${imageUrl}')`;
                    imageEl.classList.remove('bg-gray-300');
                    imageEl.classList.add('section-image'); // Adiciona classe de estilo
                } else {
                    console.error("Geração de imagem da seção falhou.");
                    imageEl.style.backgroundColor = '#d1d5db'; // gray-300
                }
            } catch (error) {
                console.error("Erro durante a chamada da API de imagem da seção:", error);
                imageEl.style.backgroundColor = '#d1d5db'; // gray-300
            } finally {
                loadingEl.classList.add('hidden');
            }
        };

        // Função para adicionar novo material
        window.addNewMaterial = async (event) => {
            event.preventDefault();

            const form = event.target;
            const title = form.title.value.trim();
            const content = form.content.value.trim();
            const category = form.category.value;
            const year = form.year.value;

            if (!title || !content) {
                document.getElementById('modalMessage').textContent = "Por favor, preencha Título e Conteúdo.";
                document.getElementById('modalMessage').classList.remove('hidden');
                return;
            }

            const materialData = {
                title: title,
                content: content,
                category: category,
                year: year,
                // O autorId é obtido do estado de autenticação, mesmo que o botão admin esteja oculto
                authorId: currentUserId, 
                authorName: "Professor Ércio Luiz",
                timestamp: Date.now()
            };

            try {
                const materialsCollectionRef = collection(db, `/artifacts/${appId}/public/data/materials`);
                await addDoc(materialsCollectionRef, materialData);

                document.getElementById('modalMessage').textContent = "Material adicionado com sucesso!";
                document.getElementById('modalMessage').classList.remove('text-red-500');
                document.getElementById('modalMessage').classList.add('text-green-500');
                form.reset();

                // Fecha o modal após 2 segundos
                setTimeout(() => {
                    window.toggleModal(false);
                }, 2000);

            } catch (e) {
                console.error("Erro ao adicionar documento:", e);
                document.getElementById('modalMessage').textContent = "Erro ao salvar material. Tente novamente.";
                document.getElementById('modalMessage').classList.remove('text-green-500');
                document.getElementById('modalMessage').classList.add('text-red-500');
            }
            document.getElementById('modalMessage').classList.remove('hidden');
        };

        // Função para buscar e renderizar materiais em tempo real (onSnapshot)
        window.fetchMaterials = () => {
            if (!db) return; // Garante que o db está inicializado

            const materialsCollectionRef = collection(db, `/artifacts/${appId}/public/data/materials`);
            // Nota: Ordenação em memória é preferida para evitar erros de índice
            const q = query(materialsCollectionRef);

            onSnapshot(q, (snapshot) => {
                const allMaterials = [];
                snapshot.forEach((doc) => {
                    allMaterials.push({ id: doc.id, ...doc.data() });
                });

                // Ordena em memória
                allMaterials.sort((a, b) => b.timestamp - a.timestamp);

                console.log("Materiais carregados:", allMaterials.length);
                renderMaterials(allMaterials);
            }, (error) => {
                console.error("Erro ao carregar materiais:", error);
                document.getElementById('contentContainer').innerHTML = `
                    <p class="text-red-500 p-4 bg-red-100 rounded-lg">
                        Erro ao carregar materiais: Verifique a conexão com o Firebase.
                    </p>
                `;
            });
        };

        // Função para renderizar os materiais nas seções
        function renderMaterials(materials) {
            const container = document.getElementById('contentContainer');
            // Mantém os containers de imagem fora para não interromper a geração
            const existingContent = container.innerHTML;
            container.innerHTML = ''; 

            const years = ['1º ano', '2º ano', '3º ano'];
            const resources = ['Planos de aula', 'Banco de questões', 'Estratégias de ensino', 'Textos didáticos', 'Textos clássicos', 'Listas de questões'];

            // 1. Renderizar Trilhas de Aprendizagem
            const trilhasHTML = `
                <section class="mb-12">
                    <div class="flex items-center mb-6 border-b-2 border-teal-200 pb-2">
                        <div id="trilhasImage" class="w-16 h-16 rounded-full mr-4 flex items-center justify-center bg-gray-300 flex-shrink-0 relative overflow-hidden section-image">
                             <div id="trilhasImageLoading" class="absolute inset-0 bg-gray-700 bg-opacity-70 flex items-center justify-center">
                                <svg class="animate-spin h-5 w-5 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                                    <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                                    <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
                                </svg>
                            </div>
                        </div>
                        <h2 class="text-3xl font-bold text-teal-700">Trilhas de Aprendizagem</h2>
                    </div>
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                        ${years.map(year => {
                            const filtered = materials.filter(m => m.category === 'Trilha' && m.year === year);
                            return `
                                <div class="p-6 bg-white rounded-xl shadow-lg hover:shadow-xl transition duration-300 border-t-4 border-teal-400">
                                    <div class="text-2xl font-semibold mb-3 text-teal-600">${year}</div>
                                    <p class="text-gray-500 mb-4">${filtered.length} materiais disponíveis</p>
                                    <ul class="space-y-2 max-h-40 overflow-y-auto">
                                        ${filtered.length > 0 ? filtered.map(m => `
                                            <li class="p-2 border-l-4 border-teal-400 bg-teal-50 rounded-r-md text-sm truncate">
                                                <a href="${m.content}" target="_blank" class="hover:text-teal-800 transition duration-150" title="${m.title} (Abre em nova aba)">
                                                    ${m.title}
                                                </a>
                                            </li>
                                        `).join('') : '<li class="text-gray-400 text-sm">Nenhum material cadastrado.</li>'}
                                    </ul>
                                </div>
                            `;
                        }).join('')}
                    </div>
                </section>
            `;
            container.innerHTML += trilhasHTML;


            // 2. Renderizar Recursos para Professores
            const recursosHTML = `
                <section>
                    <div class="flex items-center mb-6 border-b-2 border-amber-200 pb-2 mt-12">
                         <div id="recursosImage" class="w-16 h-16 rounded-full mr-4 flex items-center justify-center bg-gray-300 flex-shrink-0 relative overflow-hidden section-image">
                             <div id="recursosImageLoading" class="absolute inset-0 bg-gray-700 bg-opacity-70 flex items-center justify-center">
                                <svg class="animate-spin h-5 w-5 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                                    <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                                    <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
                                </svg>
                            </div>
                        </div>
                        <!-- TÍTULO: Materiais -->
                        <h2 class="text-3xl font-bold text-orange-700">Materiais</h2>
                    </div>
                    <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
                        ${resources.map(resource => {
                            const filtered = materials.filter(m => m.category === 'Recurso' && m.year === resource);
                            const icon = getResourceIcon(resource);
                            return `
                                <div class="p-4 bg-white rounded-lg shadow-md flex flex-col justify-between hover:shadow-lg transition duration-300 min-h-[120px] border-l-4 border-amber-400">
                                    <div class="text-xl font-medium text-orange-600 flex items-center mb-2">
                                        ${icon}
                                        <span class="ml-2">${resource}</span>
                                    </div>
                                    <p class="text-gray-500 text-sm">${filtered.length} itens</p>
                                    <div class="mt-2 text-xs max-h-16 overflow-y-auto">
                                         ${filtered.length > 0 ? filtered.map(m => `
                                            <a href="${m.content}" target="_blank" class="block hover:text-orange-800 transition duration-150 truncate" title="${m.title} (Abre em nova aba)">
                                                • ${m.title}
                                            </a>
                                        `).join('') : '<span class="text-gray-400">Vazio.</span>'}
                                    </div>
                                </div>
                            `;
                        }).join('')}
                    </div>
                </section>
            `;
            container.innerHTML += recursosHTML;

            // Função helper para ícones
            function getResourceIcon(name) {
                // Mantendo os ícones padrões, mas a cor do texto/ícone será laranja (text-orange-600)
                switch(name) {
                    case 'Planos de aula': return `<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-3 7h3m-3 4h3m-6-4h.01M9 16h.01"></path></svg>`;
                    case 'Banco de questões': return `<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8.228 9.247a1 1 0 011.002-.112l1.458.729a1 1 0 00.957 0l1.458-.729a1 1 0 011.002.112v8.487a1 1 0 01-1.002.112l-1.458-.729a1 1 0 00-.957 0l-1.458.729a1 1 0 01-1.002-.112V9.247zM16 19l2 2m0-6h.01M6 19l-2 2m16-16H4a2 2 0 00-2 2v10a2 2 0 002 2h16a2 2 0 002-2V5a2 2 0 00-2-2z"></path></svg>`;
                    case 'Estratégias de ensino': return `<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13a6.002 6.002 0 00-4.006-1.782m4.006 1.782a6.002 6.002 0 014.006-1.782m-4.006 1.782c0 2.725-3.375 3.512-6.006 5.213C6.375 14.155 4 16.592 4 19.5h16c0-2.908-2.375-5.345-5.994-7.252-2.631-1.7-6.006-2.488-6.006-5.213z"></path></svg>`;
                    case 'Textos didáticos': return `<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.47 9.283 5 7.5 5A3.5 3.5 0 004 8.5c0 2.279 2.148 3.069 3.5 4.5l.775.775m4.755-4.596l.775.775M21 12c0 1.5-1.5 3-3 3s-3-1.5-3-3 1.5-3 3-3 3 1.5 3 3z"></path></svg>`;
                    case 'Textos clássicos': return `<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-7 0H3m2 0h5M8 7h2m-2 4h4m-4 4h4"></path></svg>`;
                    case 'Listas de questões': return `<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-6 9l2 2 4-4"></path></svg>`;
                    default: return `<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path></svg>`;
                }
            }
        }

        // Função para alternar o modal de administração
        window.toggleModal = (show) => {
            const modal = document.getElementById('adminModal');
            if (show === true) {
                modal.classList.remove('hidden');
                document.getElementById('modalMessage').textContent = '';
                document.getElementById('modalMessage').classList.add('hidden');
            } else if (show === false) {
                modal.classList.add('hidden');
            } else {
                 modal.classList.toggle('hidden');
            }
        };


        // Inicia o Firebase na carga da janela
        window.onload = window.initializeFirebase;

    </script>

    <!-- Cabeçalho Principal -->
    <header class="bg-white shadow-md sticky top-0 z-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4 flex justify-between items-center">
            <div class="flex items-center">
                <h1 class="text-3xl font-extrabold text-teal-700">Filoporã</h1>
                <!-- SUBTÍTULO: Amigo do Saber, do Bom, do Belo e Verdadeiro -->
                <p class="ml-4 text-sm text-gray-500 hidden sm:block">Amigo do Saber, do Bom, do Belo e Verdadeiro</p>
            </div>
            <!-- BOTÃO DE ADMIN DISCRETO -->
            <div class="flex items-center space-x-4">
                <p id="adminPanelInfo" class="text-xs text-gray-400 hidden"></p>
                <button onclick="toggleModal(true)" 
                        class="px-4 py-2 bg-amber-500 text-white font-medium rounded-lg shadow-md hover:bg-amber-600 transition duration-150 text-sm">
                    Acesso Admin (Salvar Material)
                </button>
            </div>
        </div>
    </header>

    <!-- Seção Principal de Conteúdo -->
    <main class="flex-grow">
        <!-- Banner Interativo com Imagem Gerada -->
        <section id="mainBanner"
            class="relative h-64 md:h-80 bg-cover bg-center text-white flex flex-col justify-center items-center p-4 rounded-b-xl shadow-inner transition-all duration-500"
            style="background-image: linear-gradient(to right, rgba(20, 184, 166, 0.7), rgba(236, 72, 153, 0.7)), url('https://placehold.co/1200x320/14b8a6/ffffff?text=Carregando+Arte+Vibrante...');">

            <div id="imageLoading" class="absolute inset-0 bg-black bg-opacity-50 flex items-center justify-center hidden rounded-b-xl">
                <div class="flex flex-col items-center">
                    <svg class="animate-spin h-8 w-8 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                        <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                        <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
                    </svg>
                    <p class="mt-2 text-sm">Gerando imagem conceitual...</p>
                </div>
            </div>

            <h2 class="text-4xl md:text-5xl font-extrabold text-center drop-shadow-lg">Conhecimento que Transforma</h2>
            <!-- SUBTÍTULO: Seu portal de materiais de ensino-aprendizagem de Filosofia -->
            <p class="mt-3 text-lg md:text-xl text-center font-light italic drop-shadow-md">Seu portal de materiais de ensino-aprendizagem de Filosofia.</p>
        </section>

        <!-- Container de Conteúdo Dinâmico (Trilhas e Materiais) -->
        <div id="contentContainer" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
            <!-- Conteúdo será carregado dinamicamente via JavaScript -->
            <div class="text-center py-12 text-gray-500">
                <svg class="animate-spin mx-auto h-10 w-10 text-teal-500" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24"><circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle><path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path></svg>
                <p class="mt-4">Carregando materiais...</p>
            </div>
        </div>

    </main>

    <!-- Rodapé -->
    <footer class="bg-gray-800 text-white p-6 mt-10">
        <div class="max-w-7xl mx-auto text-center">
            <p class="text-sm">&copy; <span id="currentYear"></span> Filoporã - Por Professor E. Luiz Santos.</p>
            <!-- TEXTO DE SUPORTE: Incluindo Cursos Técnicos e Formação de Professores -->
            <p class="text-xs mt-1 text-gray-400">Filosofia para o Ensino Médio e Cursos Técnicos | Formação de professores.</p>
        </div>
    </footer>

    <!-- Modal de Administração (Adicionar Material) -->
    <div id="adminModal" class="fixed inset-0 bg-gray-900 bg-opacity-80 z-20 hidden flex items-center justify-center p-4">
        <div class="bg-white w-full max-w-lg p-6 rounded-xl shadow-2xl relative">
            <button onclick="toggleModal(false)" class="absolute top-3 right-3 text-gray-400 hover:text-gray-600">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
            </button>
            <h3 class="text-2xl font-bold mb-4 text-teal-700">Adicionar Novo Material</h3>
            <p class="mb-4 text-sm text-gray-500">Preencha os campos abaixo para disponibilizar um novo material no site Filoporã.</p>

            <form onsubmit="addNewMaterial(event)" class="space-y-4">
                <div>
                    <label for="title" class="block text-sm font-medium text-gray-700">Título do Material</label>
                    <input type="text" id="title" name="title" required
                           class="mt-1 block w-full border border-gray-300 rounded-md shadow-sm p-2 focus:ring-teal-500 focus:border-teal-500">
                </div>
                <div>
                    <label for="content" class="block text-sm font-medium text-gray-700">Conteúdo (Link ou Texto)</label>
                    <textarea id="content" name="content" rows="3" required
                              class="mt-1 block w-full border border-gray-300 rounded-md shadow-sm p-2 focus:ring-teal-500 focus:border-teal-500"
                              placeholder="URL para o arquivo (PDF/Drive/etc.) ou um texto breve."></textarea>
                </div>

                <div class="grid grid-cols-2 gap-4">
                    <div>
                        <label for="category" class="block text-sm font-medium text-gray-700">Categoria Principal</label>
                        <select id="category" name="category" required onchange="updateYearOptions(this.value)"
                                class="mt-1 block w-full border border-gray-300 rounded-md shadow-sm p-2 bg-white focus:ring-teal-500 focus:border-teal-500">
                            <option value="Trilha">Trilha de Aprendizagem</option>
                            <option value="Recurso">Recurso para Professor</option>
                        </select>
                    </div>
                    <div>
                        <label for="year" class="block text-sm font-medium text-gray-700">Subcategoria / Ano</label>
                        <select id="year" name="year" required
                                class="mt-1 block w-full border border-gray-300 rounded-md shadow-sm p-2 bg-white focus:ring-teal-500 focus:border-teal-500">
                            <option value="1º ano">1º ano</option>
                            <option value="2º ano">2º ano</option>
                            <option value="3º ano">3º ano</option>
                        </select>
                    </div>
                </div>

                <p id="modalMessage" class="hidden text-sm font-medium mt-3"></p>

                <button type="submit"
                        class="w-full px-4 py-2 bg-teal-600 text-white font-semibold rounded-lg shadow-md hover:bg-teal-700 transition duration-150">
                    Salvar Material
                </button>
            </form>
        </div>
    </div>

    <!-- Script auxiliar para o modal -->
    <script>
        document.getElementById('currentYear').textContent = new Date().getFullYear();

        // Função para atualizar as opções de Subcategoria/Ano
        function updateYearOptions(category) {
            const yearSelect = document.getElementById('year');
            yearSelect.innerHTML = '';
            let options = [];

            if (category === 'Trilha') {
                options = ['1º ano', '2º ano', '3º ano'];
            } else if (category === 'Recurso') {
                options = ['Planos de aula', 'Banco de questões', 'Estratégias de ensino', 'Textos didáticos', 'Textos clássicos', 'Listas de questões'];
            }

            options.forEach(option => {
                const optEl = document.createElement('option');
                optEl.value = option;
                optEl.textContent = option;
                yearSelect.appendChild(optEl);
            });
        }
    </script>
</body>
</html>