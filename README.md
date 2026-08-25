import { useState } from 'react';
import {
  Download,
  Copy,
  Check,
  X,
  FileCode,
  Terminal,
  Workflow,
  Github,
  Zap,
  ExternalLink,
  BookCheck,
} from 'lucide-react';
import confetti from 'canvas-confetti';
import { ProfileConfig } from '../types';
import { generateAutomationScript } from '../utils/scriptGenerator';

interface ExportModalProps {
  isOpen: boolean;
  onClose: () => void;
  config: ProfileConfig;
  rawMarkdown: string;
}

export function ExportModal({ isOpen, onClose, config, rawMarkdown }: ExportModalProps) {
  const [activeTab, setActiveTab] = useState<'guide' | 'readme' | 'config' | 'script' | 'action'>('guide');
  const [copiedKey, setCopiedKey] = useState<string | null>(null);
  const [checklist, setChecklist] = useState<Record<string, boolean>>({
    step1: false,
    step2: false,
    step3: false,
  });

  if (!isOpen) return null;

  const username = config.githubUsername || 'username';
  const automation = generateAutomationScript(config);

  const handleCopy = (text: string, key: string) => {
    navigator.clipboard.writeText(text);
    setCopiedKey(key);
    confetti({ particleCount: 30, spread: 50, origin: { y: 0.2 } });
    setTimeout(() => setCopiedKey(null), 2000);
  };

  const handleDownloadFile = (filename: string, content: string) => {
    const blob = new Blob([content], { type: 'text/plain;charset=utf-8' });
    const url = URL.createObjectURL(blob);
    const link = document.createElement('a');
    link.href = url;
    link.download = filename;
    document.body.appendChild(link);
    link.click();
    document.body.removeChild(link);
    URL.revokeObjectURL(url);
    confetti({ particleCount: 40, spread: 60, origin: { y: 0.2 } });
  };

  return (
    <div className="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/80 backdrop-blur-md animate-in fade-in duration-200">
      <div className="w-full max-w-3xl bg-zinc-950/95 border border-white/10 rounded-[28px] shadow-2xl overflow-hidden flex flex-col max-h-[90vh] relative">
        {/* Ambient glow */}
        <div className="absolute top-0 right-10 -z-10 w-80 h-80 bg-indigo-600/10 blur-[110px] rounded-full pointer-events-none" />

        {/* Header */}
        <div className="px-6 py-4 border-b border-white/5 flex items-center justify-between bg-zinc-950/80">
          <div className="flex items-center gap-3">
            <div className="w-9 h-9 rounded-xl bg-indigo-600/20 text-indigo-400 flex items-center justify-center border border-indigo-500/30">
              <Zap className="w-4 h-4" />
            </div>
            <div>
              <h3 className="font-bold text-white text-sm tracking-tight">
                1-Click Automation & Export Hub
              </h3>
              <p className="text-xs text-zinc-400">
                Deploy your custom standout README to GitHub in under 60 seconds
              </p>
            </div>
          </div>

          <button
            onClick={onClose}
            className="p-2 rounded-full text-zinc-400 hover:text-white hover:bg-white/10 transition"
          >
            <X className="w-4 h-4" />
          </button>
        </div>

        {/* Tab Navigation */}
        <div className="flex border-b border-white/5 px-4 pt-2 bg-zinc-950/40 overflow-x-auto scrollbar-none gap-1.5">
          {[
            { id: 'guide', label: '🚀 3-Step Setup Guide', icon: BookCheck },
            { id: 'readme', label: 'README.md', icon: FileCode },
            { id: 'config', label: 'profile.config.json', icon: FileCode },
            { id: 'script', label: 'generate-readme.js', icon: Terminal },
            { id: 'action', label: 'update-readme.yml', icon: Workflow },
          ].map((tab) => (
            <button
              key={tab.id}
              onClick={() => setActiveTab(tab.id as any)}
              className={`py-2 px-3.5 text-xs font-semibold rounded-t-xl whitespace-nowrap transition flex items-center gap-1.5 border-b-2 ${
                activeTab === tab.id
                  ? 'border-indigo-500 text-indigo-400 bg-white/5'
                  : 'border-transparent text-zinc-400 hover:text-zinc-200'
              }`}
            >
              <tab.icon className="w-3.5 h-3.5" />
              <span>{tab.label}</span>
            </button>
          ))}
        </div>

        {/* Modal Content Area */}
        <div className="flex-1 overflow-y-auto p-6 text-xs text-zinc-300 space-y-5">
          {/* ================= 1. GUIDE ================= */}
          {activeTab === 'guide' && (
            <div className="space-y-5">
              <div className="p-4 bg-white/5 border border-white/10 rounded-2xl space-y-1.5">
                <span className="font-bold text-white text-xs flex items-center gap-2">
                  <Github className="w-4 h-4 text-indigo-400" />
                  How the Special GitHub Profile Repository Works
                </span>
                <p className="text-zinc-300 text-[11px] leading-relaxed">
                  GitHub displays a <code className="text-indigo-300">README.md</code> at the top of your profile if you create a public repository with the exact same name as your username: <code className="text-indigo-300">github.com/{username}/{username}</code>.
                </p>
              </div>

              {/* Interactive Setup Checklist */}
              <div className="space-y-3">
                <h4 className="font-bold text-white text-xs tracking-tight">Interactive Deployment Checklist</h4>

                {/* Step 1 */}
                <div
                  onClick={() => setChecklist({ ...checklist, step1: !checklist.step1 })}
                  className={`p-4 rounded-2xl border transition cursor-pointer flex items-start gap-3.5 ${
                    checklist.step1
                      ? 'bg-emerald-950/20 border-emerald-500/40 text-emerald-200'
                      : 'bg-white/5 border-white/5 hover:bg-white/[0.08]'
                  }`}
                >
                  <div
                    className={`w-5 h-5 rounded-full flex items-center justify-center shrink-0 mt-0.5 border ${
                      checklist.step1
                        ? 'bg-emerald-500 border-emerald-400 text-white'
                        : 'border-zinc-700 bg-zinc-900'
                    }`}
                  >
                    {checklist.step1 && <Check className="w-3.5 h-3.5" />}
                  </div>
                  <div className="space-y-1">
                    <span className="font-bold text-white text-xs block">
                      1. Create repository <code className="text-indigo-300">{username}/{username}</code>
                    </span>
                    <p className="text-zinc-400 text-[11px]">
                      Go to GitHub, click <b>New repository</b>, name it <code>{username}</code>, check <b>Public</b> and <b>Add a README file</b>.
                    </p>
                    <a
                      href="https://github.com/new"
                      target="_blank"
                      rel="noopener"
                      onClick={(e) => e.stopPropagation()}
                      className="text-[11px] text-indigo-400 hover:underline inline-flex items-center gap-1 font-semibold pt-1"
                    >
                      Open github.com/new <ExternalLink className="w-3 h-3" />
                    </a>
                  </div>
                </div>

                {/* Step 2 */}
                <div
                  onClick={() => setChecklist({ ...checklist, step2: !checklist.step2 })}
                  className={`p-4 rounded-2xl border transition cursor-pointer flex items-start gap-3.5 ${
                    checklist.step2
                      ? 'bg-emerald-950/20 border-emerald-500/40 text-emerald-200'
                      : 'bg-white/5 border-white/5 hover:bg-white/[0.08]'
                  }`}
                >
                  <div
                    className={`w-5 h-5 rounded-full flex items-center justify-center shrink-0 mt-0.5 border ${
                      checklist.step2
                        ? 'bg-emerald-500 border-emerald-400 text-white'
                        : 'border-zinc-700 bg-zinc-900'
                    }`}
                  >
                    {checklist.step2 && <Check className="w-3.5 h-3.5" />}
                  </div>
                  <div className="space-y-1.5">
                    <span className="font-bold text-white text-xs block">
                      2. Paste or upload the README.md
                    </span>
                    <p className="text-zinc-400 text-[11px]">
                      Replace the contents of README.md with the generated markdown below.
                    </p>
                    <div className="pt-1 flex gap-2">
                      <button
                        onClick={(e) => {
                          e.stopPropagation();
                          handleCopy(rawMarkdown, 'readme-btn');
                        }}
                        className="px-3.5 py-1.5 bg-white/5 hover:bg-white/10 text-zinc-200 border border-white/10 font-semibold rounded-full text-[11px] flex items-center gap-1 transition"
                      >
                        {copiedKey === 'readme-btn' ? <Check className="w-3 h-3 text-emerald-400" /> : <Copy className="w-3 h-3" />}
                        Copy README.md
                      </button>
                      <button
                        onClick={(e) => {
                          e.stopPropagation();
                          handleDownloadFile('README.md', rawMarkdown);
                        }}
                        className="px-3.5 py-1.5 bg-indigo-600 hover:bg-indigo-500 text-white font-semibold rounded-full text-[11px] flex items-center gap-1 transition shadow-sm"
                      >
                        <Download className="w-3 h-3" /> Download File
                      </button>
                    </div>
                  </div>
                </div>

                {/* Step 3 */}
                <div
                  onClick={() => setChecklist({ ...checklist, step3: !checklist.step3 })}
                  className={`p-4 rounded-2xl border transition cursor-pointer flex items-start gap-3.5 ${
                    checklist.step3
                      ? 'bg-emerald-950/20 border-emerald-500/40 text-emerald-200'
                      : 'bg-white/5 border-white/5 hover:bg-white/[0.08]'
                  }`}
                >
                  <div
                    className={`w-5 h-5 rounded-full flex items-center justify-center shrink-0 mt-0.5 border ${
                      checklist.step3
                        ? 'bg-emerald-500 border-emerald-400 text-white'
                        : 'border-zinc-700 bg-zinc-900'
                    }`}
                  >
                    {checklist.step3 && <Check className="w-3.5 h-3.5" />}
                  </div>
                  <div className="space-y-1">
                    <span className="font-bold text-white text-xs block">
                      3. Enable 24-Hour Automated Cron Updating (Optional)
                    </span>
                    <p className="text-zinc-400 text-[11px]">
                      Add <code>profile.config.json</code>, <code>generate-readme.js</code>, and <code>.github/workflows/update-readme.yml</code> to have GitHub automatically refresh your stats and snake game!
                    </p>
                  </div>
                </div>
              </div>
            </div>
          )}

          {/* ================= 2. README.MD ================= */}
          {activeTab === 'readme' && (
            <div className="space-y-3">
              <div className="flex items-center justify-between">
                <span className="font-mono text-zinc-400 text-xs">README.md</span>
                <div className="flex gap-2">
                  <button
                    onClick={() => handleCopy(rawMarkdown, 'readme')}
                    className="px-3 py-1 bg-white/5 hover:bg-white/10 text-zinc-200 border border-white/10 rounded-full text-xs font-semibold flex items-center gap-1 transition"
                  >
                    {copiedKey === 'readme' ? <Check className="w-3.5 h-3.5 text-emerald-400" /> : <Copy className="w-3.5 h-3.5" />}
                    Copy
                  </button>
                  <button
                    onClick={() => handleDownloadFile('README.md', rawMarkdown)}
                    className="px-3.5 py-1 bg-indigo-600 hover:bg-indigo-500 text-white rounded-full text-xs font-semibold flex items-center gap-1 transition"
                  >
                    <Download className="w-3.5 h-3.5" /> Download
                  </button>
                </div>
              </div>
              <pre className="p-4 bg-zinc-900 border border-white/10 rounded-2xl overflow-x-auto text-xs font-mono text-zinc-300 max-h-96">
                <code>{rawMarkdown}</code>
              </pre>
            </div>
          )}

          {/* ================= 3. PROFILE.CONFIG.JSON ================= */}
          {activeTab === 'config' && (
            <div className="space-y-3">
              <div className="flex items-center justify-between">
                <span className="font-mono text-zinc-400 text-xs">profile.config.json</span>
                <div className="flex gap-2">
                  <button
                    onClick={() => handleCopy(automation.configJson, 'config')}
                    className="px-3 py-1 bg-white/5 hover:bg-white/10 text-zinc-200 border border-white/10 rounded-full text-xs font-semibold flex items-center gap-1 transition"
                  >
                    {copiedKey === 'config' ? <Check className="w-3.5 h-3.5 text-emerald-400" /> : <Copy className="w-3.5 h-3.5" />}
                    Copy
                  </button>
                  <button
                    onClick={() => handleDownloadFile('profile.config.json', automation.configJson)}
                    className="px-3.5 py-1 bg-indigo-600 hover:bg-indigo-500 text-white rounded-full text-xs font-semibold flex items-center gap-1 transition"
                  >
                    <Download className="w-3.5 h-3.5" /> Download
                  </button>
                </div>
              </div>
              <pre className="p-4 bg-zinc-900 border border-white/10 rounded-2xl overflow-x-auto text-xs font-mono text-zinc-300 max-h-96">
                <code>{automation.configJson}</code>
              </pre>
            </div>
          )}

          {/* ================= 4. GENERATE SCRIPT ================= */}
          {activeTab === 'script' && (
            <div className="space-y-3">
              <div className="flex items-center justify-between">
                <span className="font-mono text-zinc-400 text-xs">generate-readme.js</span>
                <div className="flex gap-2">
                  <button
                    onClick={() => handleCopy(automation.generateScript, 'script')}
                    className="px-3 py-1 bg-white/5 hover:bg-white/10 text-zinc-200 border border-white/10 rounded-full text-xs font-semibold flex items-center gap-1 transition"
                  >
                    {copiedKey === 'script' ? <Check className="w-3.5 h-3.5 text-emerald-400" /> : <Copy className="w-3.5 h-3.5" />}
                    Copy
                  </button>
                  <button
                    onClick={() => handleDownloadFile('generate-readme.js', automation.generateScript)}
                    className="px-3.5 py-1 bg-indigo-600 hover:bg-indigo-500 text-white rounded-full text-xs font-semibold flex items-center gap-1 transition"
                  >
                    <Download className="w-3.5 h-3.5" /> Download
                  </button>
                </div>
              </div>
              <pre className="p-4 bg-zinc-900 border border-white/10 rounded-2xl overflow-x-auto text-xs font-mono text-zinc-300 max-h-96">
                <code>{automation.generateScript}</code>
              </pre>
            </div>
          )}

          {/* ================= 5. GITHUB WORKFLOW ================= */}
          {activeTab === 'action' && (
            <div className="space-y-3">
              <div className="flex items-center justify-between">
                <span className="font-mono text-zinc-400 text-xs">.github/workflows/update-readme.yml</span>
                <div className="flex gap-2">
                  <button
                    onClick={() => handleCopy(automation.githubActionYaml, 'action')}
                    className="px-3 py-1 bg-white/5 hover:bg-white/10 text-zinc-200 border border-white/10 rounded-full text-xs font-semibold flex items-center gap-1 transition"
                  >
                    {copiedKey === 'action' ? <Check className="w-3.5 h-3.5 text-emerald-400" /> : <Copy className="w-3.5 h-3.5" />}
                    Copy
                  </button>
                  <button
                    onClick={() => handleDownloadFile('update-readme.yml', automation.githubActionYaml)}
                    className="px-3.5 py-1 bg-indigo-600 hover:bg-indigo-500 text-white rounded-full text-xs font-semibold flex items-center gap-1 transition"
                  >
                    <Download className="w-3.5 h-3.5" /> Download
                  </button>
                </div>
              </div>
              <pre className="p-4 bg-zinc-900 border border-white/10 rounded-2xl overflow-x-auto text-xs font-mono text-zinc-300 max-h-96">
                <code>{automation.githubActionYaml}</code>
              </pre>
            </div>
          )}
        </div>
      </div>
    </div>
  );
}
