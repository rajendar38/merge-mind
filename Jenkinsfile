pipeline {
    agent any
    
    environment {
        OPENAI_API_KEY = credentials('openai-api-key')
        LLM_API_URL = 'https://llm-proxy.codio.com/api/providers/openai/v1/chat/completions'
        LLM_MODEL = 'gpt-3.5-turbo'
    }
    
    stages {
        stage('Build') {
            steps {
                script {
                    executeWithLLMErrorAnalysis('Build') {
                        echo "Building application..."
                        // Your build code here
                        sh 'echo "Compiling code..."'
                        
                        // Simulate a potential error (remove this in real use)
                        //sh 'exit 1'
                        mvn clean
                    }
                }
            }
        }
        
        stage('Test') {
            steps {
                script {
                    executeWithLLMErrorAnalysis('Test') {
                        echo "Running tests..."
                        // Your test code here
                        sh 'echo "Running unit tests..."'
                        
                        // Simulate error
                        // error "Test failed: Expected 5 but got 3"
                    }
                }
            }
        }
        
        stage('Deploy') {
            steps {
                script {
                    executeWithLLMErrorAnalysis('Deploy') {
                        echo "Deploying application..."
                        // Your deploy code here
                        sh 'echo "Deploying to production..."'
                    }
                }
            }
        }
    }
    
    post {
        failure {
            script {
                echo "\n╔══════════════════════════════════════════════════════════╗"
                echo "║  Pipeline Failed - Check LLM Analysis in Console Output  ║"
                echo "╚══════════════════════════════════════════════════════════╝\n"
            }
        }
    }
}

// ============================================================================
// HELPER FUNCTION: Execute stage with automatic LLM error analysis
// ============================================================================

def executeWithLLMErrorAnalysis(String stageName, Closure stageCode) {
    try {
        // Execute the actual stage code
        stageCode()
        
    } catch (Exception e) {
        echo "\n✗ ERROR in stage: ${stageName}"
        echo "Error message: ${e.message}"
        echo "\n" + "═" * 70
        echo "🤖 Calling LLM to analyze error..."
        echo "═" * 70 + "\n"
        
        // Get recent logs for context
        def recentLogs = getRecentLogs(20)
        
        // Call LLM to analyze the error
        def analysis = analyzeErrorWithLLM(stageName, e.message, recentLogs)
        
        // Display the analysis
        echo "\n╔════════════════════════════════════════════════════════════╗"
        echo "║            🤖 LLM ERROR ANALYSIS                           ║"
        echo "╚════════════════════════════════════════════════════════════╝\n"
        echo analysis
        echo "\n" + "═" * 70 + "\n"
        
        // Re-throw the error to fail the stage
        throw e
    }
}

// ============================================================================
// FUNCTION: Call LLM to analyze error
// ============================================================================

def analyzeErrorWithLLM(String stageName, String errorMessage, String logs) {
    try {
        // Build the prompt for LLM
        def prompt = """You are a Jenkins CI/CD expert. A pipeline stage failed with an error.

Stage: ${stageName}
Error: ${errorMessage}

Recent Console Output:
${logs}

Please provide:
1. Root cause of the error
2. Step-by-step solution to fix it
3. Prevention tips

Keep your response concise and actionable."""
        
        // Escape special characters for JSON
        def escapedPrompt = prompt.replaceAll('"', '\\\\"').replaceAll('\n', '\\\\n')
        
        def response = sh(
            script: """
                curl -s -X POST ${LLM_API_URL} \
                -H "Content-Type: application/json" \
                -H "Authorization: Bearer \${OPENAI_API_KEY}" \
                -d '{
                    "model": "${LLM_MODEL}",
                    "messages": [
                        {
                            "role": "system",
                            "content": "You are a helpful Jenkins CI/CD troubleshooting assistant. Provide clear, actionable solutions."
                        },
                        {
                            "role": "user",
                            "content": "${escapedPrompt}"
                        }
                    ],
                    "max_tokens": 500,
                    "temperature": 0.7
                }'
            """,
            returnStdout: true
        ).trim()
        
        // Parse response
        def json = new groovy.json.JsonSlurper().parseText(response)
        
        if (json.error) {
            return "⚠ LLM Analysis Failed: ${json.error.message}"
        }
        
        if (json.choices && json.choices.size() > 0) {
            return json.choices[0].message.content
        } else {
            return "⚠ Unable to get LLM analysis"
        }
        
    } catch (Exception e) {
        return "⚠ LLM call failed: ${e.message}"
    }
}

// ============================================================================
// FUNCTION: Get recent console logs for context
// ============================================================================

def getRecentLogs(int numLines = 20) {
    try {
        def logs = currentBuild.rawBuild.getLog(numLines)
        return logs.join('\n')
    } catch (Exception e) {
        return "Unable to fetch logs: ${e.message}"
    }
}
