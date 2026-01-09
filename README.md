# bsdymit.github.io

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ministry Calendar 2026-2027</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Inter', sans-serif; }
        .hidden-section { display: none; }
        .opacity-dim { opacity: 0.5; filter: grayscale(100%); }
    </style>
</head>
<body class="bg-gray-50 min-h-screen p-4 md:p-8">
    <div class="max-w-7xl mx-auto">
        <!-- Header -->
        <header class="text-center mb-10">
            <h1 class="text-3xl md:text-4xl font-bold text-gray-800 mb-2">Ministry Calendar</h1>
            <p class="text-gray-500 font-medium">January 2026 — April 2027</p>
        </header>
        <!-- Interactive Legend / Toggles -->
        <div class="flex flex-wrap justify-center gap-4 mb-8 text-sm font-medium select-none">
            <button id="btn-launching" onclick="toggleSection('launching')" class="flex items-center gap-2 px-4 py-2 bg-white rounded-full shadow-sm border border-emerald-200 hover:bg-emerald-50 transition-all cursor-pointer active:scale-95">
                <span class="w-3 h-3 rounded-full bg-emerald-500"></span>
                <span class="text-emerald-800">Launching (Show/Hide)</span>
            </button>
            <button id="btn-planning" onclick="toggleSection('planning')" class="flex items-center gap-2 px-4 py-2 bg-white rounded-full shadow-sm border border-amber-200 hover:bg-amber-50 transition-all cursor-pointer active:scale-95">
                <span class="w-3 h-3 rounded-full bg-amber-500"></span>
                <span class="text-amber-800">Planning (Show/Hide)</span>
            </button>
        </div>
        <!-- ROW 1: SPRING 2026 -->
        <section class="mb-12">
            <h2 class="text-xl font-bold text-gray-700 border-b-2 border-gray-200 pb-2 mb-6">Spring 2026</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
                <!-- Jan 26 -->
                <div class="bg-white rounded-xl shadow-sm border border-gray-100 overflow-hidden flex flex-col transition-all hover:shadow-md">
                    <div class="bg-gray-800 text-white text-center py-2 font-bold uppercase tracking-wide text-sm">January 2026</div>
                    <div class="p-4 flex-1 flex flex-col gap-4">
                        <div class="launching-block bg-emerald-50 p-3 rounded-lg border border-emerald-100 flex-1">
                            <h3 class="text-emerald-800 font-bold text-xs uppercase mb-2">🚀 Launching</h3>
                            <ul class="text-sm text-emerald-900 space-y-1">
                                <li>• WCS Prayer (2nd)</li>
                                <li>• Staff Retreat (8th)</li>
                                <li>• Simpson Spring Term (12th)</li>
                                <li>• Women's Night (23rd)</li>
                                <li>• Women's Bible Study (24th)</li>
                            </ul>
                        </div>
                        <div class="planning-block bg-amber-50 p-3 rounded-lg border border-amber-100">
                            <h3 class="text-amber-800 font-bold text-xs uppercase mb-2">📝 Planning</h3>
                            <ul class="text-sm text-amber-900 space-y-1">
                                <li>• Member Meeting</li>
                                <li>• Daddy-Daughter Dance</li>
                                <li>• Membership Class</li>
                                <li>• Summer 2026 (VBS)</li>
                            </ul>
                        </div>
                    </div>
                </div>
                <!-- Feb 26 -->
                <div class="bg-white rounded-xl shadow-sm border border-gray-100 overflow-hidden flex flex-col transition-all hover:shadow-md">
                    <div class="bg-gray-800 text-white text-center py-2 font-bold uppercase tracking-wide text-sm">February 2026</div>
                    <div class="p-4 flex-1 flex flex-col gap-4">
                        <div class="launching-block bg-emerald-50 p-3 rounded-lg border border-emerald-100 flex-1">
                            <h3 class="text-emerald-800 font-bold text-xs uppercase mb-2">🚀 Launching</h3>
                            <ul class="text-sm text-emerald-900 space-y-1">
                                <li>• Member Meeting (1st)</li>
                                <li>• WCS Prayer (6th)</li>
                                <li>• Souper Bowl (8th)</li>
                                <li>• Member Class (15th-Mar 8)</li>
                                <li>• Daddy-Daughter Dance (15th)</li>
                                <li>• Parenting Huddle (21st)</li>
                            </ul>
                        </div>
                        <div class="planning-block bg-amber-50 p-3 rounded-lg border border-amber-100">
                            <h3 class="text-amber-800 font-bold text-xs uppercase mb-2">📝 Planning</h3>
                            <ul class="text-sm text-amber-900 space-y-1">
                                <li>• CityLight Soccer</li>
                                <li>• Mission to the City (M2TC)</li>
                                <li>• Summer 2026</li>
                            </ul>
                        </div>
                    </div>
                </div>
                <!-- Mar 26 -->
                <div class="bg-white rounded-xl shadow-sm border border-gray-100 overflow-hidden flex flex-col transition-all hover:shadow-md">
                    <div class="bg-gray-800 text-white text-center py-2 font-bold uppercase tracking-wide text-sm">March 2026</div>
                    <div class="p-4 flex-1 flex flex-col gap-4">
                        <div class="launching-block bg-emerald-50 p-3 rounded-lg border border-emerald-100 flex-1">
                            <h3 class="text-emerald-800 font-bold text-xs uppercase mb-2">🚀 Launching</h3>
                            <ul class="text-sm text-emerald-900 space-y-1">
                                <li>• Prayer & Worship Night (6th)</li>
                                <li>• Singles Huddle (13th)</li>
                                <li>• Simpson Spring Break / Mission Trip</li>
                                <li>• Marriage Huddle (27th)</li>
                            </ul>
                        </div>
                        <div class="planning-block bg-amber-50 p-3 rounded-lg border border-amber-100">
                            <h3 class="text-amber-800 font-bold text-xs uppercase mb-2">📝 Planning</h3>
                            <ul class="text-sm text-amber-900 space-y-1">
                                <li>• Mission to the City (M2TC)</li>
                                <li>• Summer 2026</li>
                            </ul>
                        </div>
                    </div>
                </div>
                <!-- Apr 26 -->
                <div class="bg-white rounded-xl shadow-sm border border-gray-100 overflow-hidden flex flex-col transition-all hover:shadow-md">
                    <div class="bg-gray-800 text-white text-center py-2 font-bold uppercase tracking-wide text-sm">April 2026</div>
                    <div class="p-4 flex-1 flex flex-col gap-4">
                        <div class="launching-block bg-emerald-50 p-3 rounded-lg border border-emerald-100 flex-1">
                            <h3 class="text-emerald-800 font-bold text-xs uppercase mb-2">🚀 Launching</h3>
                            <ul class="text-sm text-emerald-900 space-y-1">
                                <li>• WCS Prayer (3rd)</li>
                                <li>• Good Friday (3rd)</li>
                                <li>• Easter (5th)</li>
                                <li>• CityLight Registration (25th)</li>
                                <li>• Member Meeting (26th)</li>
                                <li>• Simpson Finals (28-30th)</li>
                            </ul>
                        </div>
                        <div class="planning-block bg-amber-50 p-3 rounded-lg border border-amber-100">
                            <h3 class="text-amber-800 font-bold text-xs uppercase mb-2">📝 Planning</h3>
                            <ul class="text-sm text-amber-900 space-y-1">
                                <li>• Summer 2026</li>
                                <li>• CityLight Soccer</li>
                                <li>• Mission to the City (M2TC)</li>
                                <li>• Child Dedications</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
        </section>
        <!-- ROW 2: SUMMER 2026 -->
        <section class="mb-12">
            <h2 class="text-xl font-bold text-gray-700 border-b-2 border-gray-200 pb-2 mb-6">Summer 2026</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
                <!-- May 26 -->
                <div class="bg-white rounded-xl shadow-sm border border-gray-100 overflow-hidden flex flex-col transition-all hover:shadow-md">
                    <div class="bg-gray-700 text-white text-center py-2 font-bold uppercase tracking-wide text-sm">May 2026</div>
                    <div class="p-4 flex-1 flex flex-col gap-4">
                        <div class="launching-block bg-emerald-50 p-3 rounded-lg border border-emerald-100 flex-1">
                            <h3 class="text-emerald-800 font-bold text-xs uppercase mb-2">🚀 Launching</h3>
                            <ul class="text-sm text-emerald-900 space-y-1">
                                <li>• WCS Prayer (1st)</li>
                                <li>• Simpson Graduation (2nd)</li>
                                <li>• Member Meeting (3rd)</li>
                                <li>• Simpson May Term (4-22)</li>
                                <li>• Parenting Huddle (9th)</li>
                                <li>• M2TC (21st-24th)</li>
                            </ul>
                        </div>
                        <div class="planning-block bg-amber-50 p-3 rounded-lg border border-amber-100">
                            <h3 class="text-amber-800 font-bold text-xs uppercase mb-2">📝 Planning</h3>
                            <ul class="text-sm text-amber-900 space-y-1">
                                <li>• Summer 2026</li>
                                <li>• M2TC & Soccer</li>
                                <li>• Volleyball</li>
                                <li>• Child Dedications</li>
                            </ul>
                        </div>
                    </div>
                </div>
                <!-- Jun 26 -->
                <div class="bg-white rounded-xl shadow-sm border border-gray-100 overflow-hidden flex flex-col transition-all hover:shadow-md">
                    <div class="bg-gray-700 text-white text-center py-2 font-bold uppercase tracking-wide text-sm">June 2026</div>
                    <div class="p-4 flex-1 flex flex-col gap-4">
                        <div class="launching-block bg-emerald-50 p-3 rounded-lg border border-emerald-100 flex-1">
                            <h3 class="text-emerald-800 font-bold text-xs uppercase mb-2">🚀 Launching</h3>
                            <ul class="text-sm text-emerald-900 space-y-1">
                                <li>• Prayer & Worship (5th)</li>
                                <li>• CityLight Soccer Starts (6th)</li>
                                <li>• Child Dedications (14th)</li>
                                <li>• Volleyball League (17th)</li>
                                <li>• CF Summer (Jun 1-Aug 5)</li>
                            </ul>
                        </div>
                        <div class="planning-block bg-amber-50 p-3 rounded-lg border border-amber-100">
                            <h3 class="text-amber-800 font-bold text-xs uppercase mb-2">📝 Planning</h3>
                            <ul class="text-sm text-amber-900 space-y-1">
                                <li>• CG Leaders Retreat</li>
                                <li>• VBS</li>
                                <li>• Mother/Son Event</li>
                            </ul>
                        </div>
                    </div>
                </div>
                <!-- Jul 26 -->
                <div class="bg-white rounded-xl shadow-sm border border-gray-100 overflow-hidden flex flex-col transition-all hover:shadow-md">
                    <div class="bg-gray-700 text-white text-center py-2 font-bold uppercase tracking-wide text-sm">July 2026</div>
                    <div class="p-4 flex-1 flex flex-col gap-4">
                        <div class="launching-block bg-emerald-50 p-3 rounded-lg border border-emerald-100 flex-1">
                            <h3 class="text-emerald-800 font-bold text-xs uppercase mb-2">🚀 Launching</h3>
                            <ul class="text-sm text-emerald-900 space-y-1">
                                <li>• WCS Prayer (3rd)</li>
                                <li>• CityLight Party (11th)</li>
                                <li>• WCS VBS (20th-24th)</li>
                                <li>• Unite HS Retreat (23-27)</li>
                                <li>• CG Leaders Retreat (30-1)</li>
                            </ul>
                        </div>
                        <div class="planning-block bg-amber-50 p-3 rounded-lg border border-amber-100">
                            <h3 class="text-amber-800 font-bold text-xs uppercase mb-2">📝 Planning</h3>
                            <ul class="text-sm text-amber-900 space-y-1">
                                <li>• Fall Launch</li>
                                <li>• Men's Retreat</li>
                                <li>• Mother/Son Event</li>
                            </ul>
                        </div>
                    </div>
                </div>
                <!-- Aug 26 -->
                <div class="bg-white rounded-xl shadow-sm border border-gray-100 overflow-hidden flex flex-col transition-all hover:shadow-md">
                    <div class="bg-gray-700 text-white text-center py-2 font-bold uppercase tracking-wide text-sm">August 2026</div>
                    <div class="p-4 flex-1 flex flex-col gap-4">
                        <div class="launching-block bg-emerald-50 p-3 rounded-lg border border-emerald-100 flex-1">
                            <h3 class="text-emerald-800 font-bold text-xs uppercase mb-2">🚀 Launching</h3>
                            <ul class="text-sm text-emerald-900 space-y-1">
                                <li>• Final VB Night (5th)</li>
                                <li>• WCS Prayer (7th)</li>
                                <li>• Unite MS Retreat (7-9th)</li>
                                <li>• CG Retreat (13th-15th)</li>
                                <li>• Member Meeting (16th)</li>
                                <li>• Simpson Arrives (28th)</li>
                            </ul>
                        </div>
                        <div class="planning-block bg-amber-50 p-3 rounded-lg border border-amber-100">
                            <h3 class="text-amber-800 font-bold text-xs uppercase mb-2">📝 Planning</h3>
                            <ul class="text-sm text-amber-900 space-y-1">
                                <li>• Fall Launch</li>
                                <li>• SW9th Open</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
        </section>
        <!-- ROW 3: FALL 2026 -->
        <section class="mb-12">
            <h2 class="text-xl font-bold text-gray-700 border-b-2 border-gray-200 pb-2 mb-6">Fall 2026</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
                <!-- Sep 26 -->
                <div class="bg-white rounded-xl shadow-sm border border-gray-100 overflow-hidden flex flex-col transition-all hover:shadow-md">
                    <div class="bg-orange-900 text-white text-center py-2 font-bold uppercase tracking-wide text-sm">September 2026</div>
                    <div class="p-4 flex-1 flex flex-col gap-4">
                        <div class="launching-block bg-emerald-50 p-3 rounded-lg border border-emerald-100 flex-1">
                            <h3 class="text-emerald-800 font-bold text-xs uppercase mb-2">🚀 Launching</h3>
                            <ul class="text-sm text-emerald-900 space-y-1">
                                <li>• Prayer & Worship (4th)</li>
                                <li>• Fall Launch (New Series)</li>
                                <li>• Women's Retreat (18-20)</li>
                                <li>• Member Class (20-Oct 11)</li>
                                <li>• Men's Retreat (25-26)</li>
                            </ul>
                        </div>
                        <div class="planning-block bg-amber-50 p-3 rounded-lg border border-amber-100">
                            <h3 class="text-amber-800 font-bold text-xs uppercase mb-2">📝 Planning</h3>
                            <ul class="text-sm text-amber-900 space-y-1">
                                <li>• Coffeehouse</li>
                                <li>• SW 9th Open Event</li>
                                <li>• Parenting Huddle</li>
                            </ul>
                        </div>
                    </div>
                </div>
                <!-- Oct 26 -->
                <div class="bg-white rounded-xl shadow-sm border border-gray-100 overflow-hidden flex flex-col transition-all hover:shadow-md">
                    <div class="bg-orange-900 text-white text-center py-2 font-bold uppercase tracking-wide text-sm">October 2026</div>
                    <div class="p-4 flex-1 flex flex-col gap-4">
                        <div class="launching-block bg-emerald-50 p-3 rounded-lg border border-emerald-100 flex-1">
                            <h3 class="text-emerald-800 font-bold text-xs uppercase mb-2">🚀 Launching</h3>
                            <ul class="text-sm text-emerald-900 space-y-1">
                                <li>• WCS Prayer (2nd)</li>
                                <li>• Simpson Retreat (16-19)</li>
                                <li>• Marriage Huddle (23rd)</li>
                            </ul>
                        </div>
                        <div class="planning-block bg-amber-50 p-3 rounded-lg border border-amber-100">
                            <h3 class="text-amber-800 font-bold text-xs uppercase mb-2">📝 Planning</h3>
                            <ul class="text-sm text-amber-900 space-y-1">
                                <li>• Coffeehouse</li>
                                <li>• Singles Huddle</li>
                            </ul>
                        </div>
                    </div>
                </div>
                <!-- Nov 26 -->
                <div class="bg-white rounded-xl shadow-sm border border-gray-100 overflow-hidden flex flex-col transition-all hover:shadow-md">
                    <div class="bg-orange-900 text-white text-center py-2 font-bold uppercase tracking-wide text-sm">November 2026</div>
                    <div class="p-4 flex-1 flex flex-col gap-4">
                        <div class="launching-block bg-emerald-50 p-3 rounded-lg border border-emerald-100 flex-1">
                            <h3 class="text-emerald-800 font-bold text-xs uppercase mb-2">🚀 Launching</h3>
                            <ul class="text-sm text-emerald-900 space-y-1">
                                <li>• WCS Prayer (6th)</li>
                                <li>• Women's Coffeehouse (7th)</li>
                                <li>• Member Meeting (15th)</li>
                            </ul>
                        </div>
                        <div class="planning-block bg-amber-50 p-3 rounded-lg border border-amber-100">
                            <h3 class="text-amber-800 font-bold text-xs uppercase mb-2">📝 Planning</h3>
                            <ul class="text-sm text-amber-900 space-y-1">
                                <li>• Christmas Eve</li>
                                <li>• Christmas Carol Night</li>
                            </ul>
                        </div>
                    </div>
                </div>
                <!-- Dec 26 -->
                <div class="bg-white rounded-xl shadow-sm border border-gray-100 overflow-hidden flex flex-col transition-all hover:shadow-md">
                    <div class="bg-orange-900 text-white text-center py-2 font-bold uppercase tracking-wide text-sm">December 2026</div>
                    <div class="p-4 flex-1 flex flex-col gap-4">
                        <div class="launching-block bg-emerald-50 p-3 rounded-lg border border-emerald-100 flex-1">
                            <h3 class="text-emerald-800 font-bold text-xs uppercase mb-2">🚀 Launching</h3>
                            <ul class="text-sm text-emerald-900 space-y-1">
                                <li>• WCS Prayer (4th)</li>
                                <li>• Simpson Finals (9th/12th)</li>
                                <li>• Carol Sing Night (10th)</li>
                                <li>• Christmas Eve (24th)</li>
                            </ul>
                        </div>
                        <div class="planning-block bg-amber-50 p-3 rounded-lg border border-amber-100">
                            <h3 class="text-amber-800 font-bold text-xs uppercase mb-2">📝 Planning</h3>
                            <ul class="text-sm text-amber-900 space-y-1">
                                <li>• Jan Member Meeting</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
        </section>
         <!-- ROW 4: SPRING 2027 -->
         <section class="mb-12">
            <h2 class="text-xl font-bold text-gray-700 border-b-2 border-gray-200 pb-2 mb-6">Spring 2027</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
                <!-- Jan 27 -->
                <div class="bg-white rounded-xl shadow-sm border border-gray-100 overflow-hidden flex flex-col transition-all hover:shadow-md">
                    <div class="bg-gray-800 text-white text-center py-2 font-bold uppercase tracking-wide text-sm">January 2027</div>
                    <div class="p-4 flex-1 flex flex-col gap-4">
                        <div class="launching-block bg-emerald-50 p-3 rounded-lg border border-emerald-100 flex-1">
                            <h3 class="text-emerald-800 font-bold text-xs uppercase mb-2">🚀 Launching</h3>
                            <ul class="text-sm text-emerald-900 space-y-1">
                                <li>• WCS Prayer (8th)</li>
                                <li>• Simpson Spring Term (11th)</li>
                            </ul>
                        </div>
                        <div class="planning-block bg-amber-50 p-3 rounded-lg border border-amber-100">
                            <h3 class="text-amber-800 font-bold text-xs uppercase mb-2">📝 Planning</h3>
                            <ul class="text-sm text-amber-900 space-y-1">
                                <li>• Daddy-Daughter Dance</li>
                                <li>• Membership Class</li>
                            </ul>
                        </div>
                    </div>
                </div>
                <!-- Feb 27 -->
                <div class="bg-white rounded-xl shadow-sm border border-gray-100 overflow-hidden flex flex-col transition-all hover:shadow-md">
                    <div class="bg-gray-800 text-white text-center py-2 font-bold uppercase tracking-wide text-sm">February 2027</div>
                    <div class="p-4 flex-1 flex flex-col gap-4">
                        <div class="launching-block bg-emerald-50 p-3 rounded-lg border border-emerald-100 flex-1">
                            <h3 class="text-emerald-800 font-bold text-xs uppercase mb-2">🚀 Launching</h3>
                            <ul class="text-sm text-emerald-900 space-y-1">
                                <li>• WCS Prayer (5th)</li>
                                <li>• Souper Bowl (14th)</li>
                                <li>• Daddy-Daughter Dance (21st)</li>
                            </ul>
                        </div>
                        <div class="planning-block bg-amber-50 p-3 rounded-lg border border-amber-100">
                            <h3 class="text-amber-800 font-bold text-xs uppercase mb-2">📝 Planning</h3>
                            <ul class="text-sm text-amber-900 space-y-1">
                                <li>• M2TC</li>
                                <li>• CityLight Soccer</li>
                            </ul>
                        </div>
                    </div>
                </div>
                <!-- Mar 27 -->
                <div class="bg-white rounded-xl shadow-sm border border-gray-100 overflow-hidden flex flex-col transition-all hover:shadow-md">
                    <div class="bg-gray-800 text-white text-center py-2 font-bold uppercase tracking-wide text-sm">March 2027</div>
                    <div class="p-4 flex-1 flex flex-col gap-4">
                        <div class="launching-block bg-emerald-50 p-3 rounded-lg border border-emerald-100 flex-1">
                            <h3 class="text-emerald-800 font-bold text-xs uppercase mb-2">🚀 Launching</h3>
                            <ul class="text-sm text-emerald-900 space-y-1">
                                <li>• WCS Prayer (5th)</li>
                                <li>• Good Friday (26th)</li>
                                <li>• Easter (28th)</li>
                                <li>• Simpson Break (13-21)</li>
                            </ul>
                        </div>
                        <div class="planning-block bg-amber-50 p-3 rounded-lg border border-amber-100">
                            <h3 class="text-amber-800 font-bold text-xs uppercase mb-2">📝 Planning</h3>
                            <ul class="text-sm text-amber-900 space-y-1">
                                <li>• Mission to the City (M2TC)</li>
                            </ul>
                        </div>
                    </div>
                </div>
                <!-- Apr 27 -->
                <div class="bg-white rounded-xl shadow-sm border border-gray-100 overflow-hidden flex flex-col transition-all hover:shadow-md">
                    <div class="bg-gray-800 text-white text-center py-2 font-bold uppercase tracking-wide text-sm">April 2027</div>
                    <div class="p-4 flex-1 flex flex-col gap-4">
                        <div class="launching-block bg-emerald-50 p-3 rounded-lg border border-emerald-100 flex-1">
                            <h3 class="text-emerald-800 font-bold text-xs uppercase mb-2">🚀 Launching</h3>
                            <ul class="text-sm text-emerald-900 space-y-1">
                                <li>• WCS Prayer (2nd)</li>
                                <li>• Simpson Finals (28-30th)</li>
                            </ul>
                        </div>
                        <div class="planning-block bg-amber-50 p-3 rounded-lg border border-amber-100">
                            <h3 class="text-amber-800 font-bold text-xs uppercase mb-2">📝 Planning</h3>
                            <ul class="text-sm text-amber-900 space-y-1">
                                <li>• Mission to the City (M2TC)</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </div>
    <script>
        function toggleSection(type) {
            // Toggle the visibility of the blocks
            const blocks = document.querySelectorAll(`.${type}-block`);
            blocks.forEach(block => {
                block.classList.toggle('hidden-section');
            });
            // Toggle visual state of the button
            const btn = document.getElementById(`btn-${type}`);
            btn.classList.toggle('opacity-dim');
        }
    </script>
</body>
</html>
